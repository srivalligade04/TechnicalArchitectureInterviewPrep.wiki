# System Design

[← Home](Home) | [Design Patterns →](Design-Patterns)

---

## The mental model

System design is fundamentally about **managing tradeoffs under constraints**. There's no perfect architecture — only architectures that make deliberate choices about what they optimize for and what they sacrifice.

When I think about any system design problem, I anchor to three questions first:
1. What does failure look like, and how bad is it?
2. What grows fastest — users, data, or request complexity?
3. Who owns this in production, and what can they actually operate?

The last question is underrated. A brilliant architecture that a team can't debug at 2am is worse than a simpler one they understand completely.

---

## Core concepts

### Horizontal vs vertical scaling

Vertical scaling means bigger machines. It's operationally simple — no code changes — but it has a hard ceiling and creates a single point of failure. It's also expensive at the top end.

Horizontal scaling means more machines. This is where the real scalability lives, but it forces you to confront a fundamental truth: **stateful layers are hard to scale horizontally**. Stateless services (your API tier) are trivial to add more of. Databases, caches, and anything that holds state require careful coordination.

The practical implication: design services to be as stateless as possible. Push state to dedicated layers (database, cache, session store) rather than keeping it in application memory.

**Amdahl's Law** is worth knowing here. If 10% of your workload is inherently serial and can't be parallelized, you can never get more than 10× speedup no matter how many machines you add. This is why identifying the serial bottleneck is the most important part of any scaling exercise.

---

### The CAP theorem

A distributed system can guarantee at most two of:
- **Consistency** — every read reflects the most recent write
- **Availability** — every request gets a response (even if it might be stale)
- **Partition tolerance** — the system keeps working when nodes can't communicate

Since network partitions are a physical reality you can't design away, the real choice is **CP vs AP**.

The nuanced version: most real systems are tunable. Cassandra lets you choose your quorum level per operation — you can request strong consistency for one query and accept eventual consistency for another. The CAP theorem describes extremes; real systems live in the middle.

**PACELC** extends CAP by noting that even when there's no partition, you still face a latency/consistency tradeoff. High consistency requires synchronous replication across nodes, which adds latency. This is the more realistic framing for most day-to-day architecture decisions.

---

### Consistency models

From strongest to weakest:

| Model | What it means | When to use |
|---|---|---|
| Linearizable | Operations appear instantaneous and globally ordered | Financial transactions, distributed locks |
| Sequential | Operations appear in the order each client sent them | Most databases under normal operation |
| Causal | Causally related operations are ordered | Collaborative tools, comment threads |
| Eventual | All replicas converge *eventually* | Social feeds, shopping carts, analytics |

The instinct is always to reach for the strongest consistency. Push back on that — strong consistency means synchronous replication, which means latency, which means either slower responses or more geographic concentration. The right model depends on what "wrong" looks like in the business context.

---

### Load balancing

A load balancer distributes traffic across multiple instances. The main decisions:

**Layer 4 vs Layer 7.** L4 (TCP) is faster but can only route by IP and port. L7 (HTTP) can route by path, host header, cookie, or request body — necessary for microservices where different paths go to different services.

**Algorithms:**
- Round robin — equal turns, works well when requests are roughly uniform
- Least connections — routes to the instance with fewest in-flight requests; better when request cost varies
- Consistent hashing — the same key always routes to the same instance; critical for cache locality and sticky sessions

**Health checking** is what makes load balancers actually safe. Active checks (poll the health endpoint) plus passive checks (track error rate per instance) together ensure unhealthy instances are removed before they affect many users.

---

### Async vs sync communication

Synchronous: caller waits for a response. Simple mental model, immediate feedback, but couples the availability of both sides. If the downstream is slow or unavailable, the caller is blocked.

Asynchronous: caller sends a message and moves on. The consumer processes it when ready. This decouples availability — the producer can keep working even if the consumer is temporarily down — but introduces eventual consistency and requires more careful error handling (retries, dead letter queues, idempotency).

**My rule of thumb:** use sync when you need the result to continue (payment confirmation, auth check). Use async when the work can happen out of band (sending a confirmation email, updating a search index, generating a thumbnail).

---

### Back-of-envelope estimation

Every system design starts with numbers. The point isn't precision — it's establishing whether your proposed design is in the right ballpark.

My approach:
1. **Users** → daily active users → peak concurrent users (roughly DAU × 10% for most apps)
2. **Requests** → total requests per day → divide by 86,400 for average RPS → multiply by 3-5× for peak
3. **Data** → estimate record size → multiply by write volume → project forward 5 years
4. **Bandwidth** → peak RPS × average response size

At 10,000 RPS with 1KB responses, you need 10 MB/s of output bandwidth — easily handled. At 10,000 RPS with 1MB responses (images, video), you need 10 GB/s — now you're thinking about CDN and edge caching as a first-class concern, not an optimization.

---

### Stateless services and session management

A stateless service holds no client-specific data between requests. Any instance can handle any request. This is what makes horizontal scaling effortless.

The catch: every real application has *some* state. The pattern is to externalize it:
- Session data → Redis, signed JWTs
- User context → passed in the request (JWT claims, session token)
- Computation results → cache them in a shared layer, not in instance memory

When someone asks "why can't we just scale this service?" the answer is usually "because it's holding state somewhere." Finding where is the debugging exercise.

---

## Tradeoffs interviewers probe

**"Why not just use a bigger database?"** — the vertical scaling limit question. A good answer acknowledges that vertical scaling is often the right first move (simpler, faster to implement, no code change) but explains what breaks when you hit the ceiling: cost, single point of failure, replication lag, and eventually, the hardware limit itself.

**"How consistent does this need to be?"** — probing whether you understand that consistency is a spectrum. Most systems don't need linearizability. The interesting design conversation is: what's the cost to the user or the business if a read is 5 seconds stale? 5 minutes? 5 hours?

**"What happens when one of your nodes goes down?"** — fault tolerance thinking. The answer should cover: does the system keep serving traffic, does it degrade gracefully, and how does it recover? Stateless services behind a load balancer with health checks handle this naturally. Stateful systems (primary DB going down) need a much more detailed answer.

**"How would you handle a 10× traffic spike?"** — this is less about adding machines and more about identifying what the bottleneck actually is at 10× load. The bottleneck almost always shifts as traffic grows: first it's the application tier, then the database, then the cache, then the network.

---

## Interview Q&A

<details>
<summary><strong>Walk me through how you'd approach any system design question</strong> [know cold]</summary>

My framework, in order:

1. **Clarify requirements** — functional (what does it do?) and non-functional (how fast, how available, how consistent, what scale?)
2. **Estimate scale** — users, RPS, data volume, bandwidth. This shapes every subsequent decision.
3. **High-level design** — draw the major components and the data flow between them. Don't go deep yet.
4. **Deep dive** — pick the hardest or most interesting component and go deep. Often this is wherever state lives.
5. **Identify bottlenecks** — at the estimated scale, where does this break? What's the plan?
6. **Discuss failure modes** — what happens when each component fails? How does the system recover?

The instinct is to rush to the deep dive. Interviewers watching for senior signals want to see that you do step 1 and 2 thoroughly before drawing anything.

</details>

<details>
<summary><strong>Explain the CAP theorem and how you apply it in practice</strong> [common]</summary>

CAP says you can guarantee at most two of Consistency, Availability, and Partition Tolerance. Since you can't engineer away network partitions, the practical choice is CP (sacrifice availability to stay consistent) or AP (stay available but risk stale or conflicting data).

In practice I find it more useful to ask: "What does it look like when a user reads stale data in this system?" If the answer is "they see an old shopping cart item" — that's acceptable, lean AP. If the answer is "they overdraft their account" — that's not acceptable, lean CP.

Most production databases let you tune this. Cassandra's quorum reads/writes, for example, let you pick your consistency level per operation. The CAP theorem describes the design space; tunable systems let you navigate it based on the operation's requirements.

</details>

<details>
<summary><strong>Design a URL shortener at scale — 100M links, 10B redirects/month</strong> [common]</summary>

**Numbers first:** 10B redirects/month ≈ 3,850 RPS average, ~15K RPS peak. Write volume is much lower — maybe 1M new links/day ≈ 12 writes/sec.

**ID generation:** Base62 encode a counter from a distributed ID generator (Snowflake-style) or hash the long URL and truncate. Collision handling for hash approach: check existence, append a character and retry.

**Write path:** API → validate → generate short ID → write to primary DB → warm cache async.

**Read path (the hot path):** API → check Redis (hot links will be here) → if miss, read from DB replica → return 301 or 302 redirect → async update analytics. At this scale, the read path needs to be almost entirely cache hits.

**301 vs 302:** 301 is permanent — browsers cache it and won't hit our servers again. 302 is temporary — every redirect hits our servers, which enables click analytics. The business need for analytics usually wins.

**Scaling writes:** Single-digit writes/sec is trivial. Shard the DB by short ID prefix if you ever hit write limits.

**Scaling reads:** The read distribution will follow a power law — a tiny fraction of links get the majority of traffic. Cache the hot ones aggressively in Redis (TTL-based), put a CDN in front for the absolute hottest.

**Extensions worth mentioning:** custom aliases, expiry, abuse prevention (block known spam domains), analytics (click stream to Kafka → aggregate store).

</details>

<details>
<summary><strong>What does "eventual consistency" mean and when is it acceptable?</strong> [common]</summary>

Eventual consistency means that if no new updates are made, all replicas will *eventually* converge to the same value. There's no guarantee about how long "eventually" takes — it could be milliseconds or seconds.

It's acceptable when:
- The user experience tolerates a brief window of staleness (social media feeds, recommendation engines, product view counts)
- The operation is naturally idempotent (adding an item to a wishlist, incrementing a view counter)
- The cost of strong consistency (cross-region synchronous replication → latency) outweighs the cost of a stale read

It's not acceptable when:
- Showing stale data causes a financial discrepancy (balance, inventory)
- The system enforces a uniqueness invariant that must hold globally
- Regulatory requirements mandate it (financial audit trails)

The framing I use: "What's the worst case if a user reads data that's 5 seconds old? 5 minutes old?" That converts an abstract consistency question into a concrete business risk the team can reason about.

</details>

<details>
<summary><strong>How do you design a system to be fault-tolerant?</strong> [hard]</summary>

Fault tolerance is about the system continuing to serve some level of useful traffic when components fail — not just surviving the failure, but doing so gracefully.

The layers:

**Eliminate single points of failure.** Every component should have at least one redundant peer. Load balancers, application servers, cache nodes, database replicas — if losing one instance takes the whole system down, that's a design flaw.

**Detect failure fast.** Health checks (active polling + passive error tracking) let load balancers remove unhealthy instances before they affect many users. The faster you detect, the less impact per failure.

**Fail fast, not slow.** A service that hangs for 30 seconds before returning an error is worse than one that fails in 100ms. Timeouts on every outbound call, circuit breakers to stop calling a known-broken downstream.

**Degrade gracefully.** When a dependency fails, serve a reduced response rather than an error. Cache the last-good result, return defaults, disable the non-critical feature. A product page with no recommendations is better than a 503.

**Design for recovery.** Idempotent operations so retries are safe. Idempotency keys for payment flows. Dead letter queues for async processing so no message is silently lost.

</details>

<details>
<summary><strong>What is Amdahl's Law and why does it matter for scalability?</strong> [hard]</summary>

Amdahl's Law states that the maximum speedup from adding more processors is limited by the fraction of the work that must remain serial. If 20% of your workload is inherently sequential, the maximum possible speedup is 5× — no matter how many machines you add.

In practice this shows up as: you scale your application tier to 50 instances and throughput barely improves because every request still hits a single database for a sequential read-write. The 20% serial portion (the DB) caps your gains.

The architectural implication: **find the serial bottleneck before scaling**. Common culprits are:
- A single-primary database with no read replicas
- A distributed lock or mutex protecting a shared resource
- A synchronous external dependency that every request touches

Once you've identified the serial portion, the design questions are: can you cache it? can you shard it? can you make the access pattern async? These are more effective than simply adding more application instances.

</details>

---

## Related pages

- [Data Architecture](Data-Architecture) — databases, caching, and storage patterns
- [Design Patterns](Design-Patterns) — CQRS, Event Sourcing, and how they affect scalability
- [Reliability and Ops](Reliability-and-Ops) — SLOs and how scale affects operational complexity

---

*[← Home](Home) | [Design Patterns →](Design-Patterns)*
