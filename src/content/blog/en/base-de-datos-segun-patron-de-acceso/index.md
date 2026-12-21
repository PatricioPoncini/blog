---
title: 'Which database should I use? It depends on how you will read it'
summary: 'Picking a database because it is trendy, because it is what you know, or because it "scales" is the fastest way to be fighting it six months later. The right question is how you will read and write that data. B-trees vs LSM, rows vs columns, when each family shines and when it hurts, and why Discord, Uber, Notion and Figma reached opposite decisions facing the same problem.'
date: '2026-12-21'
draft: false
tags:
  - Backend
  - SystemDesign
  - Databases
  - Architecture
---

## Contents
- [The scene](#the-scene)
- [What an access pattern is](#what-an-access-pattern-is)
- [Two structures under everything](#two-structures-under-everything)
- [Rows or columns](#rows-or-columns)
- [Pattern by pattern](#pattern-by-pattern)
- [One system, many patterns](#one-system-many-patterns)
- [The cost of many databases](#the-cost-of-many-databases)
- [How the big ones do it](#how-the-big-ones-do-it)
- [What this does not solve](#what-this-does-not-solve)
- [Conclusion](#conclusion)

## The scene
A new project starts and someone asks: "which database do we use?". The answers are usually one of three:

- "Postgres, because it's what we know."
- "MongoDB, because it's flexible and it scales."
- "DynamoDB, because it's serverless and there's nothing to manage."

Six months later the problems show up. The sales dashboard takes 40 seconds in Postgres. In MongoDB, the report that crosses orders with products and customers turned into three queries and a hand-written join in the code. In DynamoDB, product asked for a new filter and the only way to answer it is a `Scan` of the whole table.

None of those databases is bad. All three are excellent **for one kind of access**, and nobody asked which kind was ours. "Which database should I use?" is the wrong question. The right one is: **how am I going to read and write this data?**

## What an access pattern is
The access pattern is how your application touches the data: what it asks, how often it writes, and how fast it needs the answer. It is not the data model: two systems with the same tables can have opposite patterns. Before looking at any technology, answer these:

| Question | Example answers |
|---|---|
| Do you read more than you write, or the other way around? | A catalog: 1,000 reads per write. Telemetry: almost only writes. |
| How do you look things up? | By exact key, by range, with ad hoc joins, aggregating millions of rows, by free text, by similarity. |
| Do you know the queries upfront? | An API with 5 fixed endpoints, or a data team inventing new questions every week. |
| How fast does it grow? | Thousands of rows per month, or thousands per second. |
| What latency do you need? | Milliseconds for checkout, minutes for a monthly report. |
| What happens if you read stale data? | Nothing serious (a like counter), or a disaster (a balance). |

With that answered, the list of candidates shrinks on its own. To understand **why**, we need to go one level down.

## Two structures under everything
Almost every database stores data on disk with a **B-tree** or an **LSM-tree**. Both structures have a cost; what changes is where they pay it.

![B-tree vs LSM-tree: what each one optimizes and what it costs](/photos/db-btree-vs-lsm-en.svg)

**B-tree.** Data lives in sorted pages, in a balanced tree. To read a key you go down three or four levels and you are done. To update, you find the page and modify it **in place**. This is what Postgres, MySQL (InnoDB) and SQL Server use. Reads, point or range, are fast and predictable. The cost is in writes: each one touches pages in different places on disk (random I/O) and, over time, pages end up half full.

**LSM-tree.** Writes go to an in-memory structure (the *memtable*) and to a log so they are not lost. When the memtable fills up, it is flushed to disk as a sorted, immutable file (an *SSTable*). A background process, *compaction*, keeps merging those files into levels. This is what Cassandra, ScyllaDB, RocksDB and Bigtable use. Writing is very cheap: everything is sequential. The cost is paid on reads, which may have to check the memtable and several levels to find the newest version of a key, and on compaction, which burns disk and CPU all the time.

There is an academic result that formalizes this: the **RUM conjecture** (Athanassoulis et al., 2016). A data access structure cannot optimize the cost of **Reads**, **Updates** and **Memory** at the same time: improving two makes the third worse. That is why there is no silver bullet. It is not a lack of engineering, it is a constraint of the problem.

In practice: **with massive writes, an LSM gives you room to breathe. With point reads and updates, a B-tree is hard to beat.**

## Rows or columns
The second decision that comes "from the factory" is how data is laid out inside the file: by rows or by columns.

![The same table stored by rows and by columns, against a SUM over a single column](/photos/db-row-vs-column-en.svg)

A **row-oriented** database stores each full row, one after another. It is perfect for a transactional system (OLTP): "give me order 3", "update order 3". One read and you have everything.

A **column-oriented** database stores each column separately. For `SELECT SUM(amount) FROM orders` it reads a single column, and since all values have the same type and often repeat, it compresses very well. In a table with 50 columns and a billion rows, the difference between reading one column or all 50 is the difference between seconds and minutes. This is the analytical world (OLAP): ClickHouse, BigQuery, Snowflake, DuckDB.

For the other case, the advantage flips: fetching all of order 3 means looking up one value in each file, and updating a single row in a compressed format is expensive. That is why columnar databases prefer inserts in large batches and almost no updates.

The 40-second dashboard from the scene was not a Postgres problem. It was an analytical query running on a structure designed for transactions.

## Pattern by pattern
With those two ideas, each database family can be understood as a combination of decisions. The short map:

![From access pattern to database family](/photos/db-access-pattern-map-en.svg)

**Varied queries, relationships and transactions → relational.** Postgres or MySQL. It is the default for a reason: it does not force you to know the queries upfront. A new query only needs a new index, no redesign. You get joins, constraints and transactions, and the database defends integrity even when the code has bugs (in [the ledger post](/blog/el-saldo-no-es-un-numero) we used it exactly for that). **It hurts** when writes do not fit on one machine: scaling reads with replicas is easy, but scaling writes means sharding, and most of the time you do the sharding yourself.

**Always by a known key → key-value.** Redis, DynamoDB. If the access is "give me the cart for user 42", you do not need a query optimizer: you need low, predictable latency at any scale. **It hurts** when a question shows up that does not go through the key. In DynamoDB, a `Query` needs the partition key; for everything else there is `Scan`, which reads the whole table, or a secondary index you have to plan. That is why DynamoDB design starts the opposite way from SQL: first you list the queries, then you model the tables.

**An aggregate read as a whole → document.** MongoDB, Firestore. If your natural unit is "an order with its items, address and discounts", and you almost always read and write it whole, a document avoids joins and lets each order have different fields. **It hurts** with many-to-many relationships. If the product name is copied into thousands of orders, changing it is a migration. MongoDB has `$lookup` and multi-document transactions since version 4.0, but if your model depends on them all the time, you probably wanted a relational database.

**Massive writes, reads by partition → wide-column.** Cassandra, ScyllaDB. They are distributed LSMs: they write a lot, scale by adding nodes and have no single primary. The model is "one partition, sorted inside", like a channel's messages by date. **It hurts** with anything that does not go through the partition key: there are no joins and ad hoc queries barely exist. Deleting is not free either. In an LSM, a delete is one more record (a *tombstone*) that reads must skip until compaction cleans it up. A table with many deletes becomes slow to read.

**Aggregations over billions of rows → columnar.** ClickHouse, BigQuery, Snowflake, DuckDB for local analysis. **It hurts** to use it as a transactional database: updating a row, deleting a user or doing a thousand single-row inserts per second are things it was not designed for. The healthy pattern is to write to the transactional database and copy to the columnar one.

**Time-ordered data with retention → time series.** TimescaleDB (on Postgres), Prometheus, InfluxDB. Almost everything is *append*, queries are by time window, and old data is summarized (*downsampling*) or dropped in whole blocks. **Cardinality hurts.** In Prometheus, every unique combination of labels is a new series. Adding `user_id` as a label on a metric can turn ten series into ten million.

**Free text and relevance → search.** Elasticsearch, OpenSearch. An inverted index answers "products that mention *waterproof running shoe*, ranked by relevance with facets by brand" much better than a `LIKE '%...%'`. **It hurts** if you treat it as the source of truth. Search is *near real-time*: what you write shows up after the next *refresh* (one second by default), and changing a field's mapping usually means reindexing everything. It is a derived copy, and should be treated as one.

**Many-hop traversals → graph.** Neo4j. "Friends of friends who bought this", "which accounts are connected to this fraudulent account in five steps or fewer". When the depth is variable, a graph walks relationships without paying a join per hop. But if your queries are one or two hops, Postgres with a recursive CTE is enough and you save a whole database.

**"Whatever is most similar to this" → vector.** pgvector, Qdrant and the like, for semantic search with embeddings. Same old question: if your volume fits in Postgres, pgvector saves you another moving part.

## One system, many patterns
Now the part that is most often forgotten: **a product does not have one access pattern, it has many.** In an e-commerce site, the cart is read by key and can be lost, orders and payments need transactions, the catalog is searched by free text, and metrics aggregate the whole history.

![An e-commerce with a source of truth in Postgres and derived copies fed by CDC](/photos/db-polyglot-ecommerce-en.svg)

There is **one source of truth**, and the other databases are **derived**: they are fed from it with CDC (*change data capture*, reading the database's change log) or with an outbox, not by the application writing to three places at once. A derived copy has a very valuable property: if it breaks, you rebuild it from the source. If Elasticsearch becomes inconsistent, you reindex. If Postgres loses data, there is nothing to rebuild from.

Redis is the exception, and that is fine: if a cart is lost, no money is lost.

## The cost of many databases
The temptation now is to use the perfect database for each pattern. Don't, at least not at the start. Every new database brings:

- **Operations.** Backups, tested restores, upgrades, monitoring, alerts, capacity. And someone on call who knows what to do when it goes down at 3 a.m.
- **Consistency across databases.** As soon as a piece of data lives in two places, you need to know what happens when one is updated and the other is not. That is the *dual write* problem, and there is no free fix.
- **Knowledge.** Cassandra tombstones, Prometheus cardinality or Postgres `VACUUM` are not learned from the docs, they are learned in incidents.

Dan McKinley summed it up in [Choose Boring Technology](https://mcfunley.com/choose-boring-technology): every company gets *"about three innovation tokens"* to spend. A new database is one of them. Spend it where the pattern asks for it, not where the technology is interesting.

And before adding a database, look at how much the one you have already covers. Postgres, with its extensions, has JSONB, full-text search with `tsvector`, pgvector, TimescaleDB and native partitioning. It is not as good as the specialized database for each of those, but it is often **good enough**, with a single database to operate.

The rule I use: **start with one database and add another when a concrete pattern justifies it with numbers.** "This report takes 40 seconds and 200 people open it every day" is a number. "Mongo scales better" is not.

## How the big ones do it
Companies with similar problems that reached different answers:

| Company | What they did | Why |
|---|---|---|
| **Amazon** | Built DynamoDB | Most of their queries were by primary key: they were paying for a relational engine they did not use. |
| **Discord** | MongoDB → Cassandra → ScyllaDB | Their main query is "the latest messages in a channel", and they designed everything around that read. |
| **Uber** | Left Postgres for MySQL | They ran tons of updates on tables with many indexes, which clashes with how Postgres versions rows. |
| **Notion** | Sharded Postgres | Almost everything you read lives inside one workspace, so they split the data by workspace. |
| **Figma** | Stayed on Postgres and partitioned it | Their model is very relational, and moving to another database was riskier than scaling the one they knew. |

Uber and Figma hit the same limit and chose opposite paths. Both decisions made sense for their access pattern and their team.

**Further reading:** [A Decade of Dynamo](https://www.allthingsdistributed.com/2017/10/a-decade-of-dynamo.html) · Discord: [billions of messages](https://discord.com/blog/how-discord-stores-billions-of-messages) and [trillions of messages](https://discord.com/blog/how-discord-stores-trillions-of-messages) · [Uber: Postgres to MySQL](https://www.uber.com/en-US/blog/postgres-to-mysql-migration/) · [Notion: sharding Postgres](https://www.notion.com/blog/sharding-postgres-at-notion) · [Figma: scaling Postgres](https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale/)

## What this does not solve
- **Patterns change.** Today's product is not the one two years from now. A well-modeled relational database is the one that adapts best to questions that do not exist yet.
- **Migrating is expensive.** Discord, Notion and Figma needed months of work and live migrations, without taking the service down.
- **Benchmarks are not your workload.** The vendor's benchmark uses its favorite pattern. The only test that counts uses your queries, your volume and your hot keys.
- **The team is a requirement too.** A database your team knows how to operate beats a theoretically better one that nobody understands when it breaks.
- **Keeping several databases in sync is another problem.** CDC, outbox and sagas are a topic of their own.

## Conclusion
There is no silver bullet, and not because good databases are missing: every structure optimizes something at the expense of something else.

Before choosing, answer:

- **Do you read more than you write, or the other way around?** That points you to a B-tree or an LSM.
- **Do you fetch whole rows or aggregate columns?** OLTP or OLAP.
- **Do you know the queries upfront?** If not, a relational database gives you flexibility. If you do, a key-value or wide-column store gives you scale.
- **What is the source of truth and what is derived?** Derived copies can be rebuilt. The source cannot.
- **Can you solve it with the database you already have?** Often, yes.

Next time someone asks "which database do we use?", answer with another question: **how are we going to read it?**

**Thanks for reading, see you in the next one!** 👋
