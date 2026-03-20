# APIs and Integration

[← Data Architecture](Data-Architecture) | [Security Architecture →](Security-Architecture)

---

## The mental model

APIs are contracts. Everything downstream from an API depends on that contract holding. The most consequential API decisions aren't about technology (REST vs gRPC vs GraphQL) — they're about contract design, versioning strategy, and how you manage the dependency graph that forms as services consume each other.

Integration patterns are about what happens between services. The choice between synchronous and asynchronous communication, between direct calls and event streams, shapes the operational characteristics of the whole system — not just the individual services involved.

---

## REST, gRPC, and GraphQL

These three technologies serve overlapping but distinct use cases. Choosing between them isn't about which is "best" — it's about which fits the client, the relationship between services, and the data model.

### REST

REST is the default for good reason. It's based on HTTP, which every platform understands. It's human-readable. HTTP caching semantics (ETags, Cache-Control) apply directly. Tooling is mature — proxies, API gateways, CDNs, monitoring tools all understand HTTP.

The core principles: resources are identified by URLs, HTTP verbs describe the action (GET retrieves, POST creates, PUT/PATCH updates, DELETE removes), and responses are stateless — each request contains everything needed to understand it.

Where REST struggles: when a client needs data from multiple resources in a single request, it often takes multiple round trips (N+1 problem). And when different clients need different subsets of the same resource, a single REST endpoint either over-fetches (returns more than needed) or under-fetches (requires additional requests).

**When to use:** public APIs, browser clients, any context where broad tooling support and human readability matter.

### gRPC

gRPC uses Protocol Buffers (protobuf) as its wire format — binary, compact, strongly typed. It generates client and server code from a `.proto` schema definition. It supports streaming (client streaming, server streaming, bidirectional), which enables patterns HTTP/1.1 can't express.

The performance advantage over REST is real: protobuf messages are typically 3-10x smaller than equivalent JSON, and binary serialization/deserialization is significantly faster. For high-throughput internal service calls, this matters.

The downsides: it's not natively browser-compatible (requires a proxy layer for browser clients), binary encoding makes debugging harder without tooling, and the code generation step adds build system complexity.

**When to use:** high-performance internal service-to-service communication, streaming use cases, polyglot environments where generated client code saves time.

### GraphQL

GraphQL lets clients specify exactly what data they need. A single endpoint handles all queries, and the client describes the shape of the response it wants. This eliminates over-fetching and under-fetching — the mobile client gets its compact response, the dashboard gets its rich response, from the same API.

The downside: GraphQL is harder to cache than REST (queries are POST requests with different bodies, which HTTP caches don't handle well). The N+1 problem is shifted but not eliminated — naive resolvers can still make many database calls per request (solved with DataLoader). Error handling is non-standard — GraphQL returns HTTP 200 even for application-level errors, which confuses monitoring tools expecting 4xx/5xx.

**When to use:** the Backend for Frontend layer serving complex UI data needs, any scenario where multiple clients need different shapes of the same underlying data.

### The practical combination

gRPC for internal service-to-service calls where performance matters. REST for public APIs and anything browser-facing. GraphQL at the aggregation/BFF layer where a UI needs data from multiple services in a single optimized response.

---

## Event-Driven Architecture

In an event-driven system, services communicate by emitting and consuming events rather than by calling each other directly. A producer publishes an event to a broker; any number of consumers react to it independently.

### What it enables

**Decoupled availability.** If the consumer is temporarily down, events accumulate in the broker and are processed when the consumer recovers. The producer doesn't need to know or care — it keeps running.

**Independent scaling.** Each consumer scales based on its own processing needs. A consumer doing expensive computation can scale up without the producer knowing.

**Natural fan-out.** One event can trigger multiple independent reactions. An `OrderPlaced` event might update inventory, send a confirmation email, update the analytics dashboard, and trigger fulfillment — all from the same event, from independent consumers, without the Order service knowing any of them exist.

**Audit log.** The event stream is a record of everything that happened, in order. This is invaluable for debugging, compliance, and reconstructing state.

### Message queues vs event streams

These solve related but different problems.

A **message queue** (SQS, RabbitMQ) distributes work. Messages are consumed once and deleted. Multiple consumers compete for messages — each message is processed by exactly one consumer. Good for distributing tasks: image processing jobs, email sends, background work.

An **event stream** (Kafka, Kinesis) retains events for a configurable period. Multiple consumer groups can each read the same events independently. Each group maintains its own offset (position in the stream). Good for: fan-out to multiple systems, event sourcing, audit logs, analytics pipelines. Replay is a first-class feature — you can reprocess the entire history.

### Key operational concerns

**At-least-once delivery.** Most brokers guarantee that every message is delivered at least once, not exactly once. A consumer might receive the same message twice (if it crashes after processing but before acknowledging). Consumers must be idempotent — processing the same event twice should produce the same result as processing it once.

**Ordering.** Kafka guarantees ordering within a partition. To ensure events for the same entity are processed in order, partition by the entity key (e.g., `user_id` as the Kafka partition key). Events from different entities may be processed out of order relative to each other.

**Dead letter queues.** When a message fails processing after N retries, it goes to a DLQ for inspection and manual replay. Never silently discard failed messages — silent failure is the hardest class of bug to debug.

**Schema evolution.** Events are written once but read by many consumers over a long time. Use Avro with a Schema Registry to enforce backward/forward compatibility rules. Consumers can tolerate unknown fields; producers can add optional fields. Removing or renaming fields is a breaking change.

---

## API Design Principles

### Backward compatibility

The hardest part of API design isn't the initial version — it's every version after that. Clients build on APIs, and breaking changes break clients.

**Additive changes are safe.** Adding a new field to a response, adding a new optional query parameter, adding a new endpoint — none of these break existing clients that ignore what they don't know.

**Breaking changes require versioning.** Removing a field, changing a field's type, changing the meaning of a field, changing error codes — these break clients.

**Versioning strategies:**
- URI versioning (`/v2/orders`) — explicit, easy to see in logs, easy to route at the gateway. The most common approach for public APIs.
- Header versioning (`Accept: application/vnd.myapi.v2+json`) — cleaner URLs but less visible.
- Content negotiation — the most REST-purist approach, but adds complexity.

**Deprecation lifecycle:** announce deprecated endpoints with Sunset headers, maintain them for a defined period (6-12 months is common), track who's still using them via analytics, then decommission.

### Idempotency

An operation is idempotent if applying it multiple times produces the same result as applying it once. This is critical for retry safety in distributed systems — network failures are common, and retrying a non-idempotent operation can create duplicates.

HTTP GET, PUT, and DELETE are idempotent by definition. POST is not. To make POST endpoints idempotent, accept an idempotency key in the request header. Store the key and the result. On a duplicate request with the same key, return the stored result without re-executing.

Redis with TTL is the typical storage layer for idempotency keys. The TTL cleans up old keys automatically without a dedicated cleanup job.

### Pagination

For any endpoint that returns a list of items, pagination is essential — unbounded lists will eventually return too much data.

**Offset pagination** (`?page=3&limit=20`) is simple and supports jumping to arbitrary pages. It breaks when items are inserted or deleted mid-read — a new item at position 0 shifts everything forward, causing the next page to skip an item or return a duplicate. Fine for static or slowly changing datasets.

**Cursor pagination** (`?cursor=eyJ...&limit=20`) uses an opaque token representing the position in the result set. Stable across inserts and deletes. Can't jump to an arbitrary page, but works correctly for infinite scrolling and real-time feeds. The right choice for high-write, large datasets.

---

## Service Mesh

A service mesh adds infrastructure-level concerns to inter-service communication without application code changes. A sidecar proxy (Envoy) sits next to each service instance. All traffic flows through the proxy.

What the mesh provides: mutual TLS between every service pair (zero trust by default), automatic retry and circuit breaking, distributed tracing for every request, traffic shaping (canary deployments, A/B testing), and load balancing with health checking.

The cost: operational complexity is significant. The control plane (Istio, Linkerd) is itself a distributed system that needs to be operated. Each sidecar adds latency (typically 1-2ms per hop). The learning curve is steep.

**When a service mesh earns its complexity:** 20+ services, mTLS required for compliance, teams writing in multiple languages (can't share a single resilience library), or consistent observability across a heterogeneous service fleet.

---

## Rate Limiting

Rate limiting protects services from being overwhelmed — by traffic spikes, misconfigured clients, or malicious requests.

**Token bucket:** A bucket holds N tokens. Each request consumes one. Tokens refill at a fixed rate. A full bucket allows short bursts up to N requests, then throttles to the refill rate. Flexible and widely used.

**Sliding window:** Maintains a count of requests in the last N seconds, weighted between the current and previous window. Smoother than fixed-window (which allows 2× the limit at window boundaries) and more accurate than token bucket for strict enforcement.

**Distributed rate limiting:** When multiple API server instances share a rate limit, they need shared state. Redis atomic operations (INCR + EXPIRE, or sorted sets for sliding windows) provide this with sub-millisecond overhead.

**The right place:** implement at the API gateway, before requests reach your services. Don't let overload traffic penetrate the service tier. Return `429 Too Many Requests` with `Retry-After` and `X-RateLimit-Remaining` headers so well-behaved clients can back off.

---

## Interview Q&A

<details>
<summary><strong>Compare REST, gRPC, and GraphQL — when do you choose each?</strong> [common]</summary>

The choice depends on three things: who the client is, what performance characteristics are needed, and how complex the data fetching is.

For public APIs or anything browser-facing, REST is the default. Broad tooling support, HTTP caching, human-readable — these are real advantages for an API that external developers will consume and debug.

For internal service-to-service calls where performance matters, gRPC. The binary protocol and code generation from `.proto` files mean less overhead per call and a strongly typed contract between services. Streaming support is a genuine capability advantage.

For a BFF layer serving complex UI needs — particularly when a web client and mobile client need different shapes of the same data — GraphQL makes the client-server interaction much more efficient. The mobile client specifies a compact query; the web client specifies a rich one. One API serves both.

In practice, these often coexist: gRPC between internal services, a GraphQL or REST gateway facing the clients.

</details>

<details>
<summary><strong>What is event-driven architecture and when does it make sense?</strong> [hard]</summary>

EDA is an architectural style where services communicate through events published to a broker, rather than through direct synchronous calls. Producers emit events without knowing who consumes them; consumers react independently.

It makes sense when: services have different availability requirements (the consumer might be batch-processing, not always running); the same event needs to trigger multiple independent reactions (fan-out); operations are long-running and shouldn't block the caller; or you want a natural audit log of what happened and when.

The things you give up: synchronous confirmation (the producer doesn't know if the consumer succeeded), easier debugging (tracing async flows requires distributed tracing tooling), and simple reasoning about system state (things happen eventually, not immediately).

The operational requirements that come with it: idempotent consumers (at-least-once delivery means processing duplicates is possible), dead letter queues for failed messages, schema versioning strategy, monitoring lag between producer and consumer.

</details>

<details>
<summary><strong>How do you design an API for backward compatibility?</strong> [know cold]</summary>

The guiding principle: additive changes are safe, everything else needs a strategy.

Safe changes: adding new response fields (clients ignore what they don't know), adding new optional request parameters, adding new endpoints, adding new enum values (unless clients do exhaustive matching).

Breaking changes: removing fields, changing field types, changing the meaning of an existing field, removing endpoints, changing error codes.

For breaking changes, introduce a new version. URI versioning (`/v2/`) is explicit and easy to route — the API gateway can route `/v1/` to the old handler and `/v2/` to the new one without clients needing to change their base URL.

Deprecation should be announced well in advance, communicated via Sunset headers on responses, and supported for long enough that clients can migrate. Track actual usage via metrics — don't decommission an "unused" endpoint based on assumption.

For internal APIs between services, contract testing (Pact) is valuable. The consumer defines the contract it depends on, and the CI pipeline runs against the provider to verify the contract isn't broken before deployment.

</details>

<details>
<summary><strong>Explain how you'd implement rate limiting across multiple API servers</strong> [hard]</summary>

Single-server rate limiting is trivial — keep a counter in memory. The challenge is sharing that counter across multiple API server instances so the limit applies globally.

Redis is the standard solution. For a token bucket: a Redis key per client (identified by API key or IP), storing the token count. A Lua script atomically checks the count, decrements it, and returns whether the request is allowed — all in one atomic operation. Set a TTL so the key expires after the window.

For sliding window: use a Redis sorted set per client, keyed by timestamp. On each request, remove members older than the window, count remaining members, add the current request's timestamp, and check against the limit. This is slightly more expensive but gives accurate sliding window behavior.

The implementation consideration: Redis calls add ~1ms of latency to every API request. Use a local in-memory counter to absorb most requests, and only sync to Redis periodically or when the local budget is exhausted. This is a micro-optimization but matters at very high RPS.

Return `429 Too Many Requests` with `Retry-After` (seconds until reset) and `X-RateLimit-Remaining` (remaining quota in current window) headers. Well-behaved clients use these to back off gracefully rather than hammering the rate limiter.

</details>

<details>
<summary><strong>What is idempotency and how do you implement it for a payment API?</strong> [know cold]</summary>

Idempotency means an operation can be applied multiple times with the same result as applying it once. For payments, this is critical: if the network drops after the payment is processed but before the response reaches the client, the client will retry — and without idempotency, you'd charge the customer twice.

Implementation: the client generates a unique idempotency key (UUID) for each payment attempt and sends it in a request header (`Idempotency-Key`). The server checks Redis or a DB table for this key. If found, return the stored result. If not found, process the payment, store the result against the key (with a TTL or permanent record), and return it.

The storage needs to be atomic — check-and-store should be a single operation (Redis `SET NX` or database unique constraint) to prevent race conditions where two requests with the same key arrive simultaneously.

The TTL question: how long to retain idempotency keys? Long enough that a retrying client is within the window (hours to days for most payment scenarios). Too long and the storage grows unboundedly.

</details>

---

## Related pages

- [System Design](System-Design) — async vs sync communication, load balancing
- [Security Architecture](Security-Architecture) — API security, OAuth for service-to-service calls
- [Reliability and Ops](Reliability-and-Ops) — circuit breakers, retry strategies for API calls

---

*[← Data Architecture](Data-Architecture) | [Security Architecture →](Security-Architecture)*
