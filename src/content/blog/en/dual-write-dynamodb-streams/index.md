---
title: 'Retrying won''t save you: the dual write problem on AWS'
summary: 'A dual write is saving to the database and publishing an event as if they were a single operation. They are not: if your Lambda dies in between, the money moved and nobody found out. Why neither retries nor transactions fix a dual write, and how to remove it on AWS with DynamoDB Streams, an outbox and a Lambda, including the limits that come with it.'
date: '2026-12-29'
draft: false
tags:
  - AWS
  - DynamoDB
  - Serverless
  - SystemDesign
  - DistributedSystems
---

## Contents
- [The scene](#the-scene)
- [What dual write is](#what-dual-write-is)
- [Fixes that don't fix anything](#fixes-that-dont-fix-anything)
- [The idea: write only once](#the-idea-write-only-once)
- [Two variants: direct stream or outbox](#two-variants-direct-stream-or-outbox)
- [The Lambda that publishes](#the-lambda-that-publishes)
- [What happens when it fails](#what-happens-when-it-fails)
- [What this doesn't solve](#what-this-doesnt-solve)
- [Pros and cons](#pros-and-cons)
- [What to monitor](#what-to-monitor)
- [When to use something else](#when-to-use-something-else)
- [Checklist](#checklist)
- [Conclusion](#conclusion)

## The scene
Ana opens her digital wallet and sends Juan $50,000. On the other side, a Lambda does two things:

1. It saves the transfer in DynamoDB.
2. It publishes a `TransferCompleted` event to SNS.

Three services depend on that event: the one that tells Juan he received money, the fraud service, and the one that sends Ana her receipt.

One day, the Lambda hits its timeout right after step 1. The money moved, but the event never left. Juan doesn't find out, Ana has no receipt, and fraud never saw the transfer. There's no clear error either: in the database, the transfer looks perfect.

## What dual write is
You have a **dual write** whenever one operation writes to two different systems that don't share a transaction. Since they can fail independently, there are four possible endings:

![The four possible endings of a dual write between DynamoDB and SNS: all good, lost event, ghost event or ambiguous timeout](/photos/dynamo-dual-write-en.svg)

The problem isn't in either of the two lines, but in the gap between them. That's why writing better code doesn't fix it.

## Fixes that don't fix anything
**Publish first, save later.** If DynamoDB rejects the write, Juan gets a notification for money he never received. That's worse than before.

**Retry.** It helps if SNS had a passing error. If it was the Lambda that died, the retries in your code died with it.

AWS can run it again: if the invocation was asynchronous, [it tries two more times by default](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html). But that new attempt starts from scratch and finds the transfer already saved. If you didn't plan for it, it duplicates the transfer. If it skips the transfer as a repeat, it skips the event too. For retries to work, something has to remember what was left pending.

**Use a DynamoDB transaction.** It's truly atomic, but only across DynamoDB items. SNS doesn't take part, so the gap is still in the same place.

The first two try to coordinate two systems. The third isn't enough on its own, but it gives us a hint: inside DynamoDB, you do have atomicity.

## The idea: write only once
If you can't write to two systems atomically, **write to one and let the second find out from the first**.

DynamoDB already ships the piece you need. [DynamoDB Streams](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html) is an ordered log of the changes in a table, kept for 24 hours. Your service saves and it's done. Then a Lambda connected to the stream receives the change and publishes it. The stream is exactly what was missing: something that remembers what's pending even if the process dies.

![The service writes only to DynamoDB, the stream records the change and a Lambda publishes it to SNS, which fans it out to three SQS queues](/photos/dynamo-streams-architecture-en.svg)

Here's what happens to the endings from before:

- **Lost event:** if the publishing Lambda crashes, the record is still in the stream and gets retried. You have 24 hours of margin, which isn't the same as "forever".
- **Ghost event:** if the write fails, there's no record and nothing to publish.
- **Ambiguous timeout:** when in doubt, publish again. The duplicate gets handled in the consumer.

SNS and SQS play a different role. DynamoDB recommends no more than two readers per shard (each of the parts a stream is split into), so attaching one Lambda per interested service doesn't scale. With a single reader that publishes to SNS, adding a consumer means adding a queue.

## Two variants: direct stream or outbox
You still have to decide **which table** gets the stream.

![Comparison between a direct stream on the transfers table and an outbox item saved in the same transaction](/photos/dynamo-direct-vs-outbox-en.svg)

### Direct stream
The stream is on the business table. The Lambda receives the item before and after the change, and works out what happened: if the transfer went from pending to completed, it's a `TransferCompleted`.

This is the simplest option, because it adds no writes. The cost shows up over time: the logic that turns changes into events depends on your schema. If someone renames a field or fixes data with a script, they can break events or trigger ones that shouldn't exist.

### Outbox item
The event is saved ready-made in an `outbox` table, in the **same transaction** as the data. The stream is on that table, and the Lambda doesn't work anything out: it publishes what it finds.

It's the same transaction we ruled out earlier, used where it does help: Ana's balance, Juan's balance, the transfer and the event are all saved, or none of them is.

The event becomes an explicit contract: you can change how you store transfers without breaking anyone. And since it stays in the table until the TTL deletes it (the expiry date DynamoDB lets you set on each item), you can publish it again even after the stream has forgotten it.

### Which one to choose

| | Direct stream | Outbox item |
|---|---|---|
| **Writes** | None extra | One more item per event, which DynamoDB writes twice because it's transactional |
| **Contract** | Tied to the table schema | Separate from the schema |
| **What happened** | Has to be worked out from before and after | The event says so |
| **Order** | Guaranteed for each transfer | Not guaranteed between events of the same transfer |
| **Replay** | Up to 24 hours | Until the TTL expires |

The order row tends to surprise people. DynamoDB Streams guarantees order **per item**. With a direct stream, every change to a transfer happens on the same item. With an outbox, `TransferCreated` and `TransferCompleted` are two different items, and nothing ensures they go out in that order.

My recommendation: **direct stream** if the event is simple and the same team owns both sides. **Outbox** if other teams consume the event or you need to be able to replay it.

## The Lambda that publishes
Its job is small: it receives a group of changes, publishes each event to SNS and reports which ones it couldn't publish. That last step is the one people tend to forget, and it hides two traps.

**Trap 1: a successful response can hide failures.** When you publish several messages together, SNS [can accept eight, reject two and still return 200](https://docs.aws.amazon.com/sns/latest/api/API_PublishBatch.html). If the Lambda doesn't check message by message, it finishes fine, the stream moves on and those two events are lost. It's the same problem you set out to solve, one step further along.

**Trap 2: retrying one record means retrying the ones after it.** By default, if anything fails the whole group is repeated. If you turn on partial failure reporting, Lambda resumes from the first failure. Even then, if the third of ten failed, everything from the fourth on is published again, even if it had already gone out.

## What happens when it fails
A shard is read in order. If a record can't be published, the ones behind it wait. And with the default settings, Lambda retries until the record expires. The [documentation](https://docs.aws.amazon.com/lambda/latest/dg/services-dynamodb-errors.html) is blunt about it: a bad record can block the shard for up to a day.

![With the default settings, a failing record blocks the shard for up to 24 hours; with limits, it's set aside in S3 and the rest move on](/photos/dynamo-streams-failure-en.svg)

The fix isn't in the code, but in how you connect the stream to the Lambda. It comes down to four decisions:

- **Limit the retries**, by count and by age. It's a trade-off: with too few, a short SNS outage discards healthy events. With too many, one broken record holds everyone up.
- **Isolate the culprit.** Lambda can split the group in two every time it fails, until the broken record is on its own and the rest move on.
- **Keep what gets discarded.** Lambda can send failures somewhere else. If that's an SQS queue or an SNS topic, you only get metadata, not the event. S3 also stores the full record.
- **Filter out what isn't a new event.** When the TTL deletes an old event from the outbox, that deletion shows up in the stream too.

One more detail: the TTL deletes by date, not because the event was published. Make it a good deal longer than the time it takes you to discover and fix a problem.

## What this doesn't solve
**Duplicates.** Processing is **at-least-once**: as long as the record doesn't expire or get discarded, the event goes out, but it may go out more than once. Every consumer has to be idempotent, for example by storing the id of the events it has already processed. SNS FIFO helps, but it only deduplicates within a five-minute window, and a retry can arrive hours later. I covered this in [Idempotency: how to design systems that survive retries](/en/blog/que-es-la-idempotencia) and put it to the test in [Idempotency in practice](/en/blog/idempotencia-en-la-practica).

**End-to-end order.** Even if the stream delivers in order, with standard SNS and SQS messages can arrive out of order. The FIFO versions keep the order you published in within each message group, but they don't fix one that was already wrong, as can happen with the outbox. The most robust option is to include a **version number** for the transfer in the event, so the consumer can spot what arrives late and decide whether to apply it or ignore it.

**The transaction as seen from outside.** What you saved together doesn't arrive together. Records from the same transaction can appear in the stream at different times, mixed with others. If a consumer needs all the data, put it in a single event.

## Pros and cons
**Pros**

- **There's no relay of your own to maintain.** Nobody queries a table every 100 ms or coordinates instances: Lambda reads the stream for you.
- **Reading the stream from Lambda is free.** You pay for the invocations, not the reads.
- **Your service depends on fewer things.** If SNS goes down, transfers keep being saved.

**Cons**

- **The 24 hours are a hard limit.** A problem that starts on Friday night and is discovered on Monday has already lost stream records.
- **Only two readers per shard**, and one recommended if you use global tables.
- **It's asynchronous.** The event goes out after you've answered the user. If something has to be ready in that same response, this isn't the way.
- **There are more pieces to debug.** An event that didn't arrive may have stopped at the stream, the Lambda, SNS or the queue.
- **It ties you to AWS.** The pattern is portable; this implementation isn't.

## What to monitor
The main metric is `IteratorAge`: how long passed between the record entering the stream and reaching your Lambda. If it grows, you're falling behind, even with no errors at all. Set the alarm in minutes, not hours: by the time it gets close to 24, you're about to lose events.

The second alarm goes on the **failure destination**. Every object in that bucket is an event nobody received. If nobody looks at it, you're back to losing events silently, only now with a backup.

## When to use something else
- **EventBridge Pipes**, if the Lambda only moves data from one place to another. It connects the stream to the destination with less code of your own.
- **Kinesis Data Streams for DynamoDB**, if 24 hours or two readers aren't enough. It retains data for up to a year and allows more consumers, but records can arrive duplicated or out of order.
- **None of this**, if nobody cares about losing an event now and then. For a usage metric, publishing directly is fine.

And if what you have is a long process across several services, with steps that can be undone, this pattern is one piece of something bigger: the [Saga pattern](/en/blog/saga-pattern-orquestacion).

**A real case:** Zalando, one of Europe's largest online fashion retailers, uses a direct stream in its payments service: a Lambda compares before and after, publishes the change and sends whatever couldn't go out to SQS. In exchange, they accept not guaranteeing order.

**Further reading:** [Zalando: publishing events with DynamoDB and Lambda](https://engineering.zalando.com/posts/2022/02/transactional-outbox-with-aws-lambda-and-dynamodb.html) · [AWS: Transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)

## Checklist
1. **Does your service write to a single system?** If it saves and also publishes, you still have a dual write.
2. **Did you choose the variant on purpose?** Direct stream for simplicity, outbox for the contract and replay.
3. **Does the Lambda check every message it published?** A 200 isn't enough.
4. **Is there a retry limit and a failure destination?** The default can block a shard for a whole day.
5. **Can consumers handle duplicates and disorder?** A unique id and a version number in every event.
6. **Is there an alarm on `IteratorAge` and another on failures?** The stream forgets after 24 hours.

## Conclusion
You don't fix a dual write by coordinating two writes better, but by doing just one. On AWS, DynamoDB Streams and a Lambda give you almost everything you need without adding servers.

The "almost" is the part that's up to you: idempotent consumers, retry limits and an alarm that goes off long before the 24 hours are up. Without that, Ana's event can still get lost. Just a little later.

**Thanks for reading, see you in the next one!** 👋
