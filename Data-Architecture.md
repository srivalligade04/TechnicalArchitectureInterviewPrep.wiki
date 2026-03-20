# Data Architecture

[← Design Patterns](Design-Patterns) | [APIs and Integration →](APIs-and-Integration)

---

## The mental model

Data architecture decisions have the longest-lasting consequences of any architectural choice. You can refactor service boundaries, swap frameworks, even rewrite services — but migrating data at scale is one of the hardest things in software engineering. Getting the storage decisions right (or at least not catastrophically wrong) matters.

My approach to any storage question: **start with the access patterns, not the data shape**. The question isn't "is this relational data?" — it's "how will the application read and write this, at what volume, with what latency requirements?"

---

## SQL vs NoSQL

The framing "SQL vs NoSQL" is a bit misleading — it groups together wildly different systems under one umbrella. More useful is to think about what each type of database is actually optimized for.

**Relational databases (Postgres, MySQL):** Optimized for flexible queries against structured, normalized data. ACID transactions mean you can update multiple tables atomically. Strong consistency by default. The right choice when your access patterns involve arbitrary queries, joins are common, the schema is relatively stable, and you need transactional integrity.

**Document stores (MongoDB, Firestore):** Optimized for retrieving entire documents by ID or a few indexed fields. Schema flexibility means the document shape can evolve without migrations. Good fit for hierarchical data where you always read the whole thing — user profiles, product catalogs, content objects. Struggles with anything that requires joins across documents.

**Wide-column stores (Cassandra, HBase):** Optimized for write-heavy, high-availability workloads at massive scale. The data model is designed around known query patterns — you define your tables based on how you'll query them, not based on normalization. Partition key must be chosen carefully to avoid hot spots. Geo-distributed by design. Not appropriate for ad-hoc queries.

**Key-value stores (Redis, DynamoDB):** Optimized for microsecond lookups by a known key. Perfect for caching, sessions, rate limiting counters, leaderboards. DynamoDB extends this with some query capabilities but is still fundamentally built around key-based access.

**Graph databases (Neo4j, Amazon Neptune):** Optimized for traversing relationships. When your queries are fundamentally about "what is connected to what and how," graph databases outperform relational databases dramatically. Social graphs, fraud detection (where multiple accounts share an address, device, card), recommendation engines.

**Vector databases (Pinecone, Weaviate, pgvector):** Optimized for similarity search over high-dimensional vectors. The storage layer behind embedding-based search, RAG systems, and semantic retrieval.

**The honest rule:** relational databases handle 90% of use cases, and you should default to one unless you have a specific reason not to. The "specific reason" is usually a well-understood access pattern that a specialized database handles orders of magnitude better.

---

## Sharding

Sharding is horizontal partitioning of a database — splitting data across multiple database instances (shards) based on some partition key.

### Why shard

A single database instance has physical limits: disk space, CPU, memory, network bandwidth, and connection count. When you hit those limits, vertical scaling (bigger machine) becomes either too expensive or impossible. Sharding distributes the data and the load.

### Strategies

**Range sharding:** Partition by ranges of the shard key (users 1-1M on shard 1, 1M-2M on shard 2). Range queries are efficient — you know exactly which shard to query. The problem: if writes cluster on a particular range (time-series data, sequential IDs), one shard gets all the writes while others sit idle. Hot spots.

**Hash sharding:** Apply a hash function to the shard key and distribute evenly. No hot spots for uniform write patterns. Range queries become scatter-gather — you have to query all shards and aggregate results. Works well when you always query by the exact shard key.

**Consistent hashing:** A ring-based approach where each node is responsible for a range of hash values. Adding or removing a node only moves a fraction of the data — proportional to 1/N of the total. This is what Cassandra and DynamoDB use. Minimizes data movement during cluster changes.

**Directory sharding:** A lookup table maps shard keys to shard locations. Maximum flexibility — you can move data around arbitrarily. The directory itself becomes a bottleneck and a single point of failure that requires its own high-availability solution.

### The cross-shard problem

The unavoidable cost of sharding: any operation that spans multiple shards is expensive. Joins, transactions, aggregations — all of these now require coordinating across network calls to multiple shard nodes. The design implication: shard by the entity that defines your primary access pattern so that the common case is a single-shard operation. For a multi-tenant SaaS app, sharding by `tenant_id` means all data for a given tenant lives on one shard.

---

## Replication

Replication keeps copies of data synchronized across multiple nodes. The goals: availability (keep serving if one node fails), durability (data isn't lost if a disk fails), and read scalability (distribute read load across replicas).

**Single-leader replication:** One primary accepts writes; replicas follow asynchronously. Simple to reason about — all writes go to one place. The tradeoff: replica lag means reads from replicas might be stale. Failover (promoting a replica to primary) has a window where you can lose data if the primary dies before replication completes.

**Multi-leader replication:** Multiple nodes accept writes. Common in multi-region setups where you want each region to accept writes locally for low latency. The hard part: if two leaders accept conflicting writes to the same record, you need a conflict resolution strategy. "Last write wins" loses data. Application-level merge logic is complex. This is why most systems prefer single-leader and accept the regional latency.

**Leaderless replication (Dynamo-style):** Any node can accept writes. Reads and writes use quorum: with N replicas, requiring W writes and R reads where W + R > N ensures at least one node that participated in a write also participates in every read. Tunable consistency — increase W and R for stronger consistency, decrease for higher availability.

---

## Caching

Caching is one of the highest-leverage performance techniques in distributed systems. Getting it wrong is also one of the most common sources of subtle, hard-to-reproduce bugs.

### Cache layers

**CDN:** Caches static assets (images, JS, CSS) and cacheable API responses at edge nodes close to users. Cache-Control headers drive eviction. A well-configured CDN can offload 90%+ of traffic from origin for media-heavy sites.

**Application-level cache:** In-memory cache within the application process (Caffeine, Guava). Fastest possible access, no network hop. Problem: cache is per-instance, so different instances might have different views. Works well for relatively static, non-user-specific data.

**Distributed cache (Redis, Memcached):** Shared cache across all application instances. Single view of cached data. Adds a network hop (typically sub-millisecond on a local network). The workhorse of most production caching architectures.

### Cache strategies

**Cache-aside (lazy loading):** Application checks cache on read. On a miss, read from database and populate the cache. On a write, invalidate or update the cache entry. Most common pattern. Simple, and the cache only contains data that's actually been requested.

**Write-through:** On a write, update both the cache and the database synchronously. Cache is always consistent with the database. Cost: every write is slower (two writes instead of one). Benefit: cache hit rate is high and staleness is avoided.

**Write-behind (write-back):** Write to cache immediately, persist to database asynchronously. Fastest writes, but data in the cache might not yet be in the database. A cache failure between write and async persist means data loss. Use only when write latency is critical and some data loss is tolerable.

**TTL-based expiry:** Every cache entry has a time-to-live. Simple, predictable. Accepts some staleness proportional to the TTL. The right default for most read-heavy data that doesn't need to be perfectly fresh.

### Cache invalidation

The "two hard things" problem. Options:

- **TTL:** Let stale entries expire naturally. Simple. Tolerate the staleness window.
- **Event-driven invalidation:** When data changes, emit an event that triggers cache invalidation. Precise freshness, but adds coupling between the write path and the cache management layer.
- **Version keys:** Append a version or timestamp to cache keys. Stale entries become unreachable rather than being explicitly evicted. Simple to implement, but cache storage grows until eviction policies clean up old versions.

The mistake I see most: caching mutable data without a clear invalidation story, then debugging mysterious staleness issues in production.

---

## OLTP vs OLAP

**OLTP (Online Transaction Processing):** Many short, concurrent read/write transactions. Normalized data, row-oriented storage, high concurrency, ACID guarantees. This is your production database — Postgres, MySQL, SQL Server.

**OLAP (Online Analytical Processing):** Complex queries over large datasets, typically for reporting and analytics. Columnar storage (reads only the columns needed by a query), MPP (massively parallel processing), no strong consistency requirements. Snowflake, BigQuery, Redshift.

The fundamental tension: the query patterns are incompatible. Running analytical queries on your production OLTP database kills query performance for your users. The solution is separation: move analytical data to a dedicated data warehouse via ETL pipelines or Change Data Capture.

**Lambda architecture:** Two parallel paths — a batch layer for historical, accurate processing and a speed layer for real-time, approximate results. Both feed a serving layer that merges them. Complex to operate.

**Kappa architecture:** Simplify by treating everything as a stream. Process all data through a streaming system (Kafka + Flink). Historical reprocessing is done by replaying the event log. Simpler operationally, but reprocessing at scale requires careful capacity planning.

---

## Change Data Capture

CDC captures every insert, update, and delete from a database's transaction log and streams those changes as events.

**How it works:** Databases like Postgres maintain a Write-Ahead Log (WAL) for crash recovery. Debezium tails this log, reads each change, and publishes it as a structured event to Kafka. No application code changes required — the database itself is the event source.

**Why it's architecturally significant:**
- Sync a search index, cache, or data warehouse with the primary DB without application-level dual writes
- Bridge between a monolith and new microservices during a migration — the monolith's DB changes become events the new services can consume
- Zero-downtime database migrations — stream data from old schema to new while both are live, cut over when they converge

---

## Interview Q&A

<details>
<summary><strong>How do you choose between SQL and NoSQL for a new system?</strong> [common]</summary>

I start with the access patterns. What queries does the application need to run? How does data get written — single records, batches, append-only? What are the latency and consistency requirements?

If the access patterns are varied and hard to predict upfront, relational gives you the most flexibility — you can add indexes and adjust queries without touching the schema. If the access patterns are known and narrow (always fetch a document by ID, always write time-series data sorted by timestamp), a specialized database will outperform a relational one significantly.

I also think about the team. A relational database is well-understood — most engineers can reason about it, debug it, and maintain it. A less common NoSQL database requires specific expertise. The operational cost of a technology that nobody on the team has run in production is real.

Default to Postgres unless there's a specific, measurable reason to use something else. The reasons I'd reach for a specialized database: write throughput that a relational database genuinely can't handle (Cassandra), embedding-based similarity search (vector database), graph traversal as the primary query pattern (graph database), or a caching layer where sub-millisecond latency is required (Redis).

</details>

<details>
<summary><strong>Explain database sharding strategies and their tradeoffs</strong> [hard]</summary>

The fundamental tension in sharding is between write distribution (avoiding hot spots) and query flexibility (not having to scatter-gather).

Range sharding is great for range queries — "all orders from November" maps cleanly to a range partition. But if writes are time-stamped or sequential, the latest range gets all the writes while older ranges sit idle. Hot spots are a serious performance problem.

Hash sharding distributes writes evenly, which eliminates hot spots. The tradeoff: range queries now require querying all shards. For a system where range queries are rare or can be served from a secondary index, this is acceptable.

Consistent hashing is what I'd recommend for systems that need to rebalance as they grow. Adding a new shard in range or hash sharding requires moving a significant fraction of data. With consistent hashing, adding a node moves only 1/N of the data. This makes capacity management much more predictable.

The cross-shard problem is the real operational cost. Choose the shard key so that the most common queries are single-shard operations. For a multi-tenant SaaS product, shard by tenant. For a social network, shard by user. The shard key defines your access pattern, not your data model.

</details>

<details>
<summary><strong>What is the difference between a data warehouse and a data lake?</strong> [common]</summary>

A data warehouse stores structured, curated data optimized for SQL analytical queries. Schema-on-write — data must conform to a defined schema before loading. Query performance is excellent because the data is organized and indexed for analytics. Storage is expensive. Examples: Snowflake, BigQuery, Redshift.

A data lake stores raw data in any format — JSON, Parquet, CSV, images, logs — in object storage (S3, GCS). Schema-on-read — you define the schema at query time. Extremely cheap storage. Query performance requires more work — you need query engines like Athena or Spark to make sense of it.

The lakehouse pattern is the current thinking: layer transactional capabilities (ACID, schema enforcement, query optimization) on top of cheap object storage using open table formats like Delta Lake or Apache Iceberg. You get most of the query performance of a warehouse at much lower storage cost, with the flexibility to store raw data.

For architecture, the key question is how data gets into the warehouse. ETL (extract, transform, load) processes raw data first and loads clean data. ELT (extract, load, transform) loads raw data first and transforms it inside the warehouse. With a data lake, you can load raw and transform lazily — you only pay the transformation cost for data you actually query.

</details>

<details>
<summary><strong>How do you handle cache invalidation at scale?</strong> [common]</summary>

Cache invalidation is hard because it's a distributed consistency problem — you're trying to keep multiple data stores (the cache and the database) in sync.

My approach depends on how stale the data can be:

If a few seconds of staleness is fine, TTL-based expiry is the right default. Simple, predictable, no coupling between the write path and the cache. Set the TTL based on how stale is acceptable, not how long you think it'll take to expire.

If staleness is not acceptable, use event-driven invalidation: when data changes, emit an event that the cache layer listens to and invalidates. This requires that every write path emits the right event, which adds coupling. The Outbox pattern ensures events are emitted reliably.

At scale, two additional patterns matter:

Cache versioning — embed a version in the cache key. When the data changes, increment the version. Old cache entries become unreachable without explicit deletion. The cache eventually evicts them via LRU. Simple to implement, avoids thundering herd on invalidation.

Read-through with stale-while-revalidate — serve the stale cache entry immediately while asynchronously refreshing it. The user gets a fast response; the cache stays fresh. Works well for data that's read frequently and changes moderately.

</details>

<details>
<summary><strong>Explain indexing strategy — how do you decide what to index?</strong> [hard]</summary>

Indexes are a read-write tradeoff. Every index speeds up reads (usually dramatically) but slows down writes (the index must be updated for every write) and uses storage. Over-indexing is a real problem — tables with too many indexes have slow inserts and high storage costs.

My process: look at the query patterns first. Which columns appear in WHERE clauses? Which appear in ORDER BY? Which appear in JOIN conditions? Those are the candidates.

The key considerations:

Cardinality — high-cardinality columns (user IDs, email addresses, UUIDs) benefit most from indexing. Low-cardinality columns (boolean flags, status enums with 3 values) often don't — the query planner may decide a full table scan is cheaper than an index scan.

Composite index column order matters. An index on `(status, created_at)` can serve queries on `status` alone, or on `(status, created_at)` together, but not on `created_at` alone. Put the most selective column first, and match the column order to your WHERE clause.

Covering indexes — if the index includes all columns the query needs (using INCLUDE or putting them in the index), the database can answer the query from the index alone without touching the table. Huge performance gains for read-heavy queries.

Partial indexes — an index on a subset of rows, filtered by a WHERE clause. An index on `(user_id) WHERE status = 'active'` is much smaller and faster than an index on all rows. Use when most queries only care about a subset of rows.

</details>

---

## Related pages

- [System Design](System-Design) — how storage decisions affect overall system scalability
- [APIs and Integration](APIs-and-Integration) — CDC and event-driven patterns that connect data layers
- [Reliability and Ops](Reliability-and-Ops) — backup, recovery, and observability for data systems

---

*[← Design Patterns](Design-Patterns) | [APIs and Integration →](APIs-and-Integration)*
