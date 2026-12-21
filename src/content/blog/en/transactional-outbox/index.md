---
title: 'The transfer was saved, the event never left: the dual write problem and the Transactional Outbox'
summary: 'Saving to the database and publishing to Kafka look like two harmless lines, but without a shared transaction a crash in between leaves money moved with nobody notified, or notifications for transfers that never happened. What dual write is, why the obvious fixes don''t work, and how the Transactional Outbox solves it, with polling or CDC.'
date: '2027-01-05'
draft: true
tags:
  - SystemDesign
  - DistributedSystems
  - Microservices
  - Kafka
  - Postgres
---

## Contents
- [The scene](#the-scene)
- [What dual write is](#what-dual-write-is)
- [Fixes that don't fix anything](#fixes-that-dont-fix-anything)
- [The pattern: the event travels with the data](#the-pattern-the-event-travels-with-the-data)
- [Two ways to drain the outbox](#two-ways-to-drain-the-outbox)
- [What the outbox doesn't solve](#what-the-outbox-doesnt-solve)
- [Running it in production](#running-it-in-production)
- [How others do it](#how-others-do-it)
- [When you don't need it](#when-you-dont-need-it)
- [Checklist](#checklist)
- [Conclusion](#conclusion)

## The scene
Ana opens her digital wallet app and sends Juan $50,000. The transfer service does two things, one after the other:

1. It saves the transfer in Postgres: debit Ana, credit Juan, commit.
2. It publishes a `TransferCompleted` event to Kafka.

Three other services hang off that event: the one that sends Juan the "You received $50,000" notification, the fraud service that analyzes every movement, and the one that generates the receipt and emails it to Ana.

Now imagine that right between step 1 and step 2 the pod restarts because of a deploy. The money moved, but the event never left. Juan gets no notification, Ana gets no receipt and, worst of all, fraud never saw the transfer. Nobody will notice until Juan calls support or an audit finds the hole.

What if we flip the order, publish first and save after? Worse. If the commit fails (a constraint, a deadlock, a timeout), Juan gets "You received $50,000" for a transfer that never existed. That's probably the most expensive support ticket a fintech can get.

This problem has a name: **dual write**. And the most common solution has another: **Transactional Outbox**.

## What dual write is
You have a dual write whenever one operation writes to **two systems that don't share a transaction**: database and broker, database and cache, database and a search index. The problem is that they can fail **independently**, and the outcome depends on exactly when things broke. There are four possible endings:

![The four possible endings of a dual write: all good, lost event, ghost event or ambiguous timeout](/photos/outbox-dual-write-en.svg)

The fourth case is the sneakiest: you published and never got the acknowledgment. If you retry, it may go out twice; if you don't, it may never have gone out.

And the key point: **this isn't a bug in your code**. You can write those two lines perfectly and the problem is still there, because it lives in the gap between them.

## Fixes that don't fix anything
When a team discovers this, it almost always tries one of these fixes. None of them closes the gap.

**Publish inside the transaction, before the commit.** That's the ghost event case: if the commit fails after publishing, the event is already out and there's no way to "unpublish" it. On top of that, the transaction stays open waiting on the network, holding locks.

**Retry.** It helps with transient errors, but if the process dies, the retries die with it. Nobody remembers there was something pending.

**Distributed transactions (2PC / XA).** A coordinator asks the database and the broker whether they're ready and then tells both to commit. But Kafka doesn't take part in XA transactions, and neither do most modern brokers. And even if they could, 2PC adds latency and couples the availability of both systems.

**Kafka transactions.** They guarantee that several writes **inside Kafka** all commit or none do. Your database isn't part of that: the gap is still there.

**Publish from a separate thread or goroutine.** The event lives in the process's memory. If the process dies, it's gone. You just moved the gap somewhere else.

All these fixes share the same flaw: they try to coordinate two systems. The way out is to stop doing that.

## The pattern: the event travels with the data
The idea behind the Transactional Outbox is almost obvious once you see it: **if you can't write to two systems atomically, write to only one**.

Instead of publishing the event to Kafka, you save it in one more table in your own database, the **outbox**, inside the **same transaction** that saves the transfer. Since it's a local Postgres transaction, you get the usual guarantee: either both are saved, or neither is.

Then a separate process, the **relay**, reads the outbox and publishes to Kafka whatever hasn't been published yet.

![Transactional Outbox architecture: the transfer and the event are saved in the same transaction, and a relay publishes them to Kafka](/photos/outbox-architecture-en.svg)

Look at what happened to the four endings from before:

- **Lost event:** impossible. If the transfer is committed, so is the event, because they were saved together. If the relay crashes, the event is still in the table, waiting.
- **Ghost event:** impossible. If the transaction rolls back, the outbox row doesn't exist either. There's nothing to publish.
- **Ambiguous timeout:** stops being a data problem. If the relay doesn't know whether Kafka got the message, it sends it again. As we'll see, that gets handled on the consumer side.

The table is very simple (it's in the diagram): a unique id per event, which entity it's about (aggregate_type and aggregate_id), what happened, the payload and when it was published. And one design detail: the event isn't "the transfers row copied over", it's a **contract** with other services. You can change how you store transfers without breaking anyone.

The price is that publishing becomes **asynchronous**: milliseconds pass between the commit and Kafka, or seconds if the relay is behind. For notifications or fraud checks that's fine. In return, the event **always** arrives.

## Two ways to drain the outbox
The relay is the piece with the most decisions. There are two ways to build it, and Chris Richardson names them in [his pattern catalog](https://microservices.io/patterns/data/transactional-outbox.html) as polling publisher and transaction log tailing.

![Polling vs CDC for reading the outbox](/photos/outbox-polling-vs-cdc-en.svg)

### Polling
A process queries the table every few milliseconds: "give me the next 100 unpublished events, in order". It publishes them to Kafka and marks them as published.

If you run several relay instances (and you should, to avoid a single point of failure), you need them not to grab the same events. In Postgres that's solved with `FOR UPDATE SKIP LOCKED`: each instance locks the rows it takes, and the others simply skip them instead of waiting.

It's the simplest option: just your database and a process. What it costs: latency equals the polling interval, and the database gets queries even when there's nothing new.

And a very common trap: storing the last published id and asking for "everything with an id greater than that". It sounds reasonable, but sequence ids are assigned at INSERT time, not at commit time. If the transaction that got id 100 takes longer than the one that got 101, the relay can see 101, move the pointer forward, and 100 shows up a moment later, when nobody is looking for it anymore. A lost event, exactly what we wanted to avoid. That's why it's safer to look for "what has no published_at" than for "what comes after the last one".

### CDC: reading the database log
The other option is to never query the table at all. Every serious database writes each change to a log before applying it: in Postgres it's the WAL, in MySQL the binlog. A **Change Data Capture** connector hooks into that log and sees every INSERT into the outbox the moment it commits.

The best-known tool for this is [Debezium](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html), which even ships a component built for this pattern, the **Outbox Event Router**. It reads the outbox rows and sends them to a topic based on the aggregate type (all transfer events go to the same topic). It also uses the aggregate_id as the message key, so every event for the same transfer lands on the same partition and keeps its order.

There's a neat trick that Gunnar Morling describes in [Debezium's original post on the pattern](https://debezium.io/blog/2019/02/19/reliable-microservices-data-exchange-with-the-outbox-pattern/): since the connector reads the log and not the table, you can insert the event and delete it **in the same transaction**. The INSERT stays in the log, Debezium publishes it and ignores the DELETE. The table is always empty and takes no space.

You get millisecond latency, zero extra queries and events in real commit order. You pay by running Debezium (usually on Kafka Connect) and understanding replication slots: a slot tells the database "don't delete the WAL I haven't read". If the connector stalls and nobody notices, the WAL grows until the disk is full.

### Which one to pick
By default, **start with polling**: a relay that queries every 100 or 500 ms is enough for most systems and adds no infrastructure. Move to CDC when latency or load demand it, or if you already run Kafka Connect.

And if you're on Postgres, there's a third variant worth knowing: the `pg_logical_emit_message` function, which writes a message straight to the WAL, as part of the current transaction, without going through any table. A CDC connector reads it like any other change. It's an outbox without the outbox.

## What the outbox doesn't solve
The outbox guarantees that no event is lost. It doesn't guarantee that each event arrives **exactly once**.

If the relay publishes the event and crashes right before marking it, it publishes it again when it comes back. As Richardson puts it plainly: the relay might publish a message more than once. The same happens with CDC if the connector restarts before saving how far it read.

That's **at-least-once** delivery, and it's why **consumers have to be idempotent**: processing the same event twice has to have the same effect as processing it once.

![The relay crashes after publishing, the event goes out twice and the consumer drops the duplicate using its inbox table](/photos/outbox-delivery-en.svg)

The most common approach is the outbox's mirror image on the other side, the **inbox**: the consumer stores the id of every event it processed, in the same transaction as its own side effect. When an event arrives, it first checks whether it already has it. If it does, it drops it. That's why the event id matters so much. If you want to go deeper, I covered this in [Idempotency: how to design systems that survive retries](/en/blog/que-es-la-idempotencia) and put it to the test in [Idempotency in practice](/en/blog/idempotencia-en-la-practica).

The combination is what matters: **at-least-once on the producer side + idempotency on the consumer side = exactly-once effect**. Juan gets a single notification, even if the event traveled twice.

The other point is **ordering**. The outbox doesn't give you a global order across every event in the system, and you almost never need one. What you do need is for events about the same entity to arrive in order: `TransferCreated` before `TransferCompleted`. You get that by using the aggregate_id as the Kafka partition key, and with a relay that publishes in order per aggregate.

One detail to watch: if you run several relay instances with `SKIP LOCKED`, two events for the same transfer can end up with different instances and go out in the wrong order. If order matters, split the work by aggregate (each instance owns a range of aggregate_id) or keep a single active instance with another on standby. CDC doesn't have this problem, because it reads the log in commit order.

## Running it in production
The pattern is simple in a diagram. In production a few things show up that are worth planning for from day one.

**The table grows.** Delete published events after a few days, or partition by date and drop whole partitions, which is much cheaper than a massive DELETE.

**The metric that matters is lag.** Knowing the relay is alive isn't enough. What you need to watch is **the age of the oldest pending event**. If that number grows, something is stuck, even if every process looks healthy. With CDC, the equivalent is how much WAL the replication slot is holding.

**Poison events.** If an event can't be published, the relay can't retry it forever and block everything behind it. You need a retry limit and a place to park it for manual review.

**The relay is a service too.** If it goes down, nothing is lost, but nothing goes out. For Juan, a notification that doesn't arrive doesn't arrive, even if it's "in the outbox". It needs alerts and more than one instance.

## How others do it
The most interesting example I found is **SeatGeek**, the ticketing platform. In [a February 2025 post](https://chairnerd.seatgeek.com/transactional-outbox-pattern/) their Data Platform team explains that publishing directly from services had exactly the dual write problem: without transactional guarantees, data ended up inconsistent.

They chose the Transactional Outbox, with Postgres, Kafka and Debezium running on Kafka Connect. But with a twist: **they have no outbox table**. Services write the event straight to the WAL with `pg_logical_emit_message`, inside the transaction, and Debezium picks it up from there. Since Debezium's built-in router didn't fit this case, they wrote their own component, integrated with the schema registry, and built a Python library (later C# too) so that publishing an event is a single call from any service.

An alternative you'll see mentioned often is **CDC directly on business tables**, with no outbox: Debezium reads changes from the transfers table and publishes them as they are. It works, but it has a hidden cost: your internal schema becomes a public contract. Any column change breaks consumers. The outbox exists precisely to separate "how I store data" from "what I tell the rest of the system".

## When you don't need it
The outbox costs one more table, process and metric. It's not always worth it.

- **If there's only one system.** If everything you need happens inside the same database, a regular transaction is enough. There's no dual write.
- **If the event is best-effort.** An analytics event that gets lost every now and then probably doesn't justify the infrastructure. A money notification does.
- **If you already use Event Sourcing.** When the event log is the source of truth, publishing means reading that log. The problem disappears by design (more on that in an upcoming post).

And if you're coordinating several services in a long-running process, like a purchase that reserves stock, charges and ships, the outbox is the piece that makes each step of a [Saga](/en/blog/saga-pattern-orquestacion) reliable. They complement each other.

## Checklist
If your service saves something and then notifies others, check this:

1. **Are there two writes with no shared transaction?** Database and broker, database and cache, database and external API. If yes, you have a dual write.
2. **Is the event saved in the same transaction as the data?** If not, there's no guarantee.
3. **Does the relay run as more than one instance without stepping on itself?** `SKIP LOCKED` with polling, or a single connector with CDC.
4. **Are consumers idempotent?** Every event with a unique id, and an inbox or a unique constraint on the other side.
5. **Do events for the same entity keep their order?** aggregate_id as the partition key.
6. **Do you measure lag?** The age of the oldest pending event, with an alert.

## Conclusion
Dual write doesn't show up in tests or in the demo. It shows up the day a deploy restarts a pod at exactly the wrong millisecond, and the money lands in one account without any other system knowing.

The Transactional Outbox solves it by no longer coordinating two systems: the event travels in the same transaction as the data, and a separate process makes sure it gets delivered. On the other side you bring idempotency, because "always arrives" comes with "sometimes arrives twice".

It's not a glamorous pattern, but it's the difference between a system that almost always notifies and one that always does. When what's moving is money, that difference is everything.

**Thanks for reading, see you in the next one!** 👋
