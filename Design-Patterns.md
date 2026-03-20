# Design Patterns

[← System Design](System-Design) | [Data Architecture →](Data-Architecture)

---

## The mental model

Design patterns at the architecture level are not about code structure — they're about **how you manage change, state, and boundaries** across a system. The patterns worth knowing for architecture interviews fall into two categories:

1. **Structural patterns** — how you organize services and their relationships (DDD, hexagonal)
2. **Behavioral patterns** — how you manage state changes and coordination across services (CQRS, Saga, Event Sourcing)

The common thread through all of them: they trade simplicity today for flexibility tomorrow. Each one adds complexity that only pays off above a certain scale or domain richness. Knowing *when not to use* a pattern is as valuable as knowing how it works.

---

## SOLID principles (at the architecture level)

These principles apply far beyond object-oriented code — they shape how you think about service boundaries and API contracts.

**Single Responsibility** — a service should have one reason to change. In practice, this maps to bounded contexts in DDD: if two teams are changing the same service for unrelated business reasons, it probably needs to be split. A service that handles user authentication and product catalog is doing too much.

**Open/Closed** — extend behavior without modifying existing code. At the architecture level: adding a new consumer of an event stream shouldn't require changing the producer. Adding a new payment method shouldn't require modifying the core checkout flow. Plugin architectures, feature flags, and the strategy pattern all serve this principle.

**Liskov Substitution** — implementations should be interchangeable with their interface. This drives contract-first API design: if you're replacing a REST endpoint with a gRPC one, the callers shouldn't notice. If they do, the contract was leaked.

**Interface Segregation** — clients shouldn't depend on interfaces they don't use. Split broad, general interfaces into focused ones. This shows up as API design: a mobile client and a web dashboard shouldn't share the same endpoint if their data needs are radically different.

**Dependency Inversion** — depend on abstractions, not concretions. The application core shouldn't import the database library directly — it should call a repository interface, and an adapter implements that interface with whatever database you're using. This is the foundation of hexagonal architecture.

---

## Domain-Driven Design

DDD is a way of structuring software so that the code reflects how the business actually thinks about the problem.

### Strategic design (the architecture-level stuff)

**Bounded Context** — a boundary within which a specific model is defined and meaningful. Inside an e-commerce platform, "Order" means something different in the Sales context (a customer request with a price) versus the Warehouse context (a set of items to pick and pack). These should be separate services with separate models, not a shared `Order` entity.

This is how DDD drives microservice boundaries: one bounded context ≈ one service (or small cluster of tightly related services). Services that share entities across bounded contexts are a design smell.

**Context Map** — how bounded contexts relate to each other. Patterns include:
- *Conformist* — downstream adopts the upstream model (common with external APIs)
- *Anti-Corruption Layer* — downstream translates the upstream model so external concepts don't leak in
- *Shared Kernel* — two teams share a common model (high coordination cost, use sparingly)

**Domain Events** — something that happened in the business domain, expressed as a named fact: `OrderPlaced`, `PaymentFailed`, `InventoryReserved`. These are the integration points between bounded contexts. The Order service emits `OrderPlaced`; the Inventory service listens and reserves stock; the Notification service listens and sends a confirmation email. No service needs to know about the others.

### Tactical design (within a service)

**Aggregate** — a cluster of domain objects treated as a unit for consistency. The root entity controls access to the aggregate and enforces all invariants. `Order` is an aggregate root; `OrderLine` is a member. You never modify an `OrderLine` directly — you go through the `Order`.

The aggregate boundary is also the transaction boundary. Everything inside one aggregate can change atomically. Spanning two aggregates in one transaction is a design smell — use eventual consistency between aggregates.

---

## CQRS

Command Query Responsibility Segregation separates the model you use for writing (commands) from the model you use for reading (queries).

**The problem it solves:** in a traditional CRUD system, you're often fighting between two conflicting requirements. Your write model needs to enforce complex business invariants, which usually means normalized data. Your read model needs to serve complex UI queries quickly, which usually means denormalized data. Trying to satisfy both with one model means compromising both.

**How it works:** Commands go to the write model (a normalized, domain-rich aggregate). The write model handles them and emits events. Those events are projected into one or more read models (denormalized, query-optimized). Different read models can serve different query needs — a dashboard view, a search index, a mobile-optimized response.

**The cost:** eventual consistency between the write and read sides. After a write command succeeds, there's a brief window where a read query might still return old data. The UI needs to handle this (optimistic updates, loading states).

**When to use it:** read/write ratio is heavily skewed; you need multiple specialized views of the same data; you're building on top of Event Sourcing; the domain is complex enough to justify two separate models.

**When not to use it:** simple CRUD applications where the read and write shapes are the same — you're adding complexity with no payoff.

---

## Event Sourcing

Instead of storing the current state of an entity, store the sequence of events that led to that state. Current state is derived by replaying the event log.

**The appeal:** you get a complete, immutable audit trail for free. You can reconstruct the state of any entity at any point in time. You can build new projections of the data without touching the original storage. It's the natural storage backend for CQRS.

**The practical reality:** schema evolution is painful. If your `OrderPlaced` event changes shape 18 months into production, you need a strategy for upcasting old events to the new format. Replaying a long event history to get the current state requires snapshots at regular intervals. The learning curve is steep.

**When it's clearly worth it:** audit requirements are a business necessity (financial systems, compliance-heavy domains), complex domain logic with many state transitions, systems where "what was the state on Tuesday?" is a common question.

**When to skip it:** most CRUD applications, teams new to the pattern, systems where the event log would grow without bound and snapshots become unwieldy.

---

## Saga pattern

The Saga pattern handles operations that span multiple services — the distributed transaction problem.

**The problem:** You can't hold a database transaction open across service boundaries. If placing an order requires deducting payment, reserving inventory, and scheduling fulfillment — and one step fails after the others have committed — you have inconsistent state across services.

**How Saga solves it:** Break the operation into a sequence of local transactions. Each step publishes an event or sends a command. If any step fails, trigger compensating transactions to undo the completed steps. There's no distributed lock, no rollback across services — just forward progress and compensation.

**Choreography:** Each service reacts to events from the previous step. No central coordinator. Services are loosely coupled and don't know about each other. Downside: the overall flow is implicit — you have to trace through event subscriptions to understand what's happening.

**Orchestration:** A saga orchestrator (often implemented as a state machine) explicitly tells each service what to do next. The overall flow is visible and centralized. Easier to add timeouts, retries, and compensation logic. Downside: the orchestrator is a new component to build and operate.

**Key requirement:** each step must be idempotent. Sagas guarantee at-least-once delivery — a step might be retried. If retrying a reservation step creates a duplicate reservation, you have a worse problem than the original failure.

---

## Outbox pattern

A practical pattern for the dual-write problem: you want to write to your database and publish an event to a message broker atomically. If you do them in sequence, a crash between the two leaves them out of sync.

**The solution:** Write the domain state change and an outbox record in the same database transaction. A separate relay process reads the outbox table and publishes to the broker, then marks records as sent. The database transaction ensures that either both the state change and the outbox record happen, or neither does.

The relay introduces at-least-once delivery (it might publish the same event twice on retry), so consumers still need to be idempotent. But you've eliminated the window where a committed state change has no corresponding event.

---

## Hexagonal architecture

Also called Ports and Adapters. The application core (your domain logic) sits in the center. Everything external — HTTP, databases, message queues, third-party services — is an adapter that connects to the core through a defined port (interface).

**Driving ports** (inbound): the interfaces the outside world calls — REST controllers, CLI commands, queue consumers. They translate external input into domain language and call the application service.

**Driven ports** (outbound): the interfaces the core calls to interact with the outside world — repository interfaces, notification service interfaces, event publisher interfaces. The adapters (Postgres repository, SendGrid notification adapter) implement these.

**Why it matters for interviews:** it's a concrete architectural pattern that enables testing without infrastructure. You can test the entire domain logic with no database, no HTTP server, no third-party calls. You can swap the database implementation without touching domain code. These are real operational advantages, not just theoretical elegance.

---

## Strangler Fig pattern

A migration strategy for incrementally replacing a legacy system without a big-bang rewrite.

The idea: new functionality is built in the new system. A routing layer (API gateway, reverse proxy) sends new requests to the new system and legacy requests to the old one. Over time, as more paths migrate, the legacy "strangles" — shrinks until it can be decommissioned.

The key insight: you can stop at any point. The legacy remains functional throughout the migration. This dramatically reduces the risk compared to a rewrite that requires cutting over everything at once.

The hard part: data synchronization between old and new systems during the transition. If both systems need to write to overlapping data, you need a strategy for keeping them in sync — CDC, shared database, or accepting some duplication.

---

## Interview Q&A

<details>
<summary><strong>What is CQRS and when should you use it?</strong> [common]</summary>

CQRS separates write operations (commands) from read operations (queries) into distinct models. The write model handles business logic and emits events. Those events project into one or more read models optimized for query patterns.

Use it when: read and write loads are very different, you need multiple specialized views of the same data (dashboard vs mobile vs search), or you're building on top of Event Sourcing. The read models can each use the right storage technology — projecting order data into Elasticsearch for search while keeping the write model in Postgres.

Don't use it for simple CRUD where the read and write shapes are the same. Two models mean two things to maintain, and the eventual consistency between them adds complexity that needs to be handled at every layer including the UI.

</details>

<details>
<summary><strong>Explain Domain-Driven Design and how it shapes service boundaries</strong> [hard]</summary>

DDD aligns software structure with business structure. The most important concept for service boundaries is the Bounded Context — a boundary within which a specific model is consistent and meaningful.

"User" in the Auth service might mean a set of credentials and roles. "User" in the Billing service might mean a payment method and subscription status. These are different models of the same real-world entity, and trying to share a single `User` entity across both creates coupling that makes each service harder to evolve independently.

The practical heuristic: if two teams need to coordinate a release because a shared entity changed, the service boundary is probably wrong. Each bounded context should own its data and define its model.

Domain Events are the integration mechanism between bounded contexts. Rather than the Order service calling the Inventory service directly (coupling), it emits an `OrderPlaced` event and the Inventory service reacts. Both services are independently deployable.

</details>

<details>
<summary><strong>Walk me through the Saga pattern for a multi-step order placement</strong> [hard]</summary>

Order placement might involve: charge payment, reserve inventory, schedule fulfillment, send confirmation email. These span four services and can't be in a single database transaction.

Using orchestration: an Order Saga orchestrator keeps track of the state. It sends a `ChargePayment` command to the Payment service. On success, it sends `ReserveInventory` to Inventory. On success, `ScheduleFulfillment` to Fulfillment, then `SendConfirmation` to Notifications.

If inventory reservation fails: the orchestrator sends `RefundPayment` to the Payment service (the compensating transaction) and marks the order as failed.

Critical details: each step must be idempotent because the saga might retry. The `ChargePayment` step should check if this idempotency key has already been charged before charging again. The orchestrator itself is a state machine persisted to a database — if it crashes mid-saga, it resumes from where it left off.

</details>

<details>
<summary><strong>What is hexagonal architecture and why would you choose it?</strong> [hard]</summary>

Hexagonal architecture puts the domain logic at the center and treats everything else — HTTP, databases, message queues — as adapters connecting through defined interfaces (ports).

The concrete benefit is testability. You can test the entire application domain with no database, no HTTP server, no queue. The tests are fast and deterministic because there's no infrastructure to set up or tear down. When a test fails, you know it's a domain logic bug, not a flaky integration.

The other benefit is replaceability. If you start with Postgres and later need to migrate to DynamoDB, the domain logic doesn't change — you write a new repository adapter. If you add a new trigger for a workflow (CLI, cron job, Kafka consumer), it's a new driving adapter calling the same application service.

The cost is the initial setup — you're writing interfaces and adapters that feel like boilerplate at first. It pays off when the system grows and you have multiple teams touching it.

</details>

<details>
<summary><strong>What is the Outbox pattern and what problem does it solve?</strong> [hard]</summary>

The dual-write problem: you commit a state change to your database and then try to publish an event to Kafka. If the app crashes between the commit and the publish, the state changed but no event was emitted. Any service depending on that event to react has now missed it.

The Outbox pattern wraps both writes in a single transaction. The application writes the domain state change AND an outbox record (the event payload) to the database in one transaction. A separate relay process reads pending outbox records and publishes them to Kafka, then marks them as published.

Since the relay may publish the same record twice on retry (crash between publish and mark-as-published), consumers must be idempotent — check the event ID before processing, or design operations that are safe to repeat.

</details>

---

## Related pages

- [System Design](System-Design) — scalability patterns that interact with CQRS and Event Sourcing
- [APIs and Integration](APIs-and-Integration) — event-driven architecture and how Domain Events flow between services
- [Data Architecture](Data-Architecture) — storage patterns for event logs and read model projections

---

*[← System Design](System-Design) | [Data Architecture →](Data-Architecture)*
