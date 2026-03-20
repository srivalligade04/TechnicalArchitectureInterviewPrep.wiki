# Reliability and Ops

[← Security Architecture](Security-Architecture) | [Cloud and Infrastructure →](Cloud-and-Infrastructure)

---

## The mental model

Reliability is not a feature you add at the end — it's a set of architectural decisions made throughout design and development. The systems I've seen fail most expensively weren't missing features; they were missing the operational thinking that comes from asking "what happens when this breaks?" at every step.

The core shift in thinking: **reliability is about recovery speed, not just prevention**. You can't prevent all failures. The systems that handle failures best are the ones that detect them quickly, contain the blast radius, and recover automatically or at least predictably.

---

## SLIs, SLOs, and SLAs

These three terms are often confused but serve distinct purposes.

**SLI (Service Level Indicator):** A specific, measurable signal of how a service is behaving. Latency (the p99 response time for requests), error rate (percentage of requests returning 5xx), availability (fraction of requests that succeed), throughput (requests per second the system handles).

The key discipline: SLIs should be measured from the user's perspective. A request that times out in the load balancer before reaching your service is still a failed request from the user's point of view — your internal metrics might not capture it.

**SLO (Service Level Objective):** A target value for an SLI over a time window. "p99 latency below 300ms, measured over a 30-day rolling window." "Availability above 99.9% per month."

SLOs are the internal contracts that drive engineering decisions. A team with a 99.9% availability SLO has roughly 43 minutes of acceptable downtime per month. A team with a 99.99% SLO has 4.3 minutes. The engineering work required to achieve each is radically different — the latter likely requires active-active multi-AZ deployment, while the former might be achievable with a single-region deployment with health checks.

**SLA (Service Level Agreement):** A contractual commitment (usually with financial consequences) built on top of SLOs. You set SLAs looser than your SLOs — if your internal SLO is 99.9%, your SLA might be 99.5%. The gap between them is your operational buffer.

**Error budget:** 1 − SLO. If your SLO is 99.9%, your error budget is 0.1% of requests per month, or about 43 minutes of full downtime. The error budget is the key concept that makes SLOs actionable: when the error budget is depleted, you freeze feature work and focus entirely on reliability. When the budget is healthy, you can ship faster.

---

## The Three Pillars of Observability

You can't reason about a system you can't see. Observability is the degree to which you can understand the internal state of a system from its external outputs.

### Logs

Structured logs (JSON, not free-form text) that record specific events: "request received," "database query executed," "payment processed." Every log entry should carry enough context to be actionable without access to the originating code — the request ID, user ID, operation name, duration, and result.

The things that make logs actually useful:
- **Structured format** — machine-parseable, filterable, indexable
- **Correlation ID** — a single ID that follows a request through every service it touches, so you can trace the full path of one request through dozens of log lines across many services
- **Log levels** — ERROR for failures that need attention, WARN for unexpected-but-handled situations, INFO for normal operations, DEBUG for development (never in production at high volume)

The things that make logs dangerous:
- Logging PII or sensitive data in plaintext
- Over-logging on hot paths (can become a performance bottleneck)
- Logging without context (a log line that says "error" with no surrounding information is worse than no log)

### Metrics

Metrics are numeric measurements aggregated over time — counters, gauges, histograms. Unlike logs (which record individual events), metrics tell you about the rate, distribution, and trend of events.

Two frameworks for deciding what to measure:

**RED (for services):** Rate (requests per second), Errors (error rate), Duration (latency distribution). These three tell you almost everything about whether a service is healthy.

**USE (for resources):** Utilization (how busy is this resource?), Saturation (how much work is waiting?), Errors (is anything failing?). Applied to CPU, memory, disk, network — tells you whether infrastructure is the bottleneck.

Histograms for latency — not averages. P50, P95, P99 tell a very different story than the mean. The mean can look fine while a significant fraction of users experience unacceptable latency.

### Traces

Distributed tracing follows a single request through every service it touches. A trace is a tree of spans — each span represents one operation (an HTTP call, a database query, a cache lookup) with its timing, metadata, and relationship to parent spans.

This is the observability tool that answers "why is this specific request slow?" when the service-level metrics look fine on average. You can find the specific span that's taking too long — often a database query that's slow for a specific query shape, or a downstream service that's degraded for certain inputs.

OpenTelemetry is the standard for instrumentation — vendor-neutral SDK that exports to any backend (Jaeger, Tempo, Datadog, Honeycomb). Instrument once, switch backends without code changes.

---

## Alerting

Alerting is where observability becomes actionable. Good alerting is harder than it sounds.

### The core principle: alert on symptoms, not causes

An alert that fires because CPU is at 80% is a cause-based alert. It might or might not affect users. An alert that fires because the error rate has exceeded the SLO budget burn rate is a symptom-based alert — it fires when users are actually affected.

Alert on SLO burn rate: if you're burning your 30-day error budget at a rate that would exhaust it in 1 hour, that's an urgent page. If you're burning it at a rate that would exhaust it in 3 days, that's a ticket for business hours. The burn rate translates urgency into something calibrated against actual user impact.

### Alert fatigue

Every alert that pages someone and turns out to be harmless erodes trust in the alerting system. Engineers start ignoring pages because they've been burned by false positives too many times. This is one of the most insidious failure modes in operational culture.

Track false positive rate as a metric. When an alert fires, was it actionable? Did it represent real user impact? Alerts with high false positive rates should be tuned or removed.

Every alert that pages should have a runbook linked from the alert itself — a document explaining what the alert means, how to diagnose it, and the typical remediation steps. An alert without a runbook is an alert that wastes time.

---

## Incident Response

How a team responds to incidents matters as much as how the system handles them technically.

**Detection to alert:** Monitoring catches the anomaly and fires. The faster detection happens, the lower the time-to-page. Aim for minutes, not hours.

**Alert to acknowledgement:** Someone is paged and picks up the incident. On-call rotation with clear escalation paths. A paged engineer who doesn't acknowledge within a defined window should trigger escalation automatically.

**Triage:** What's the impact? Who is affected? Is this a partial degradation or a full outage? The first job is characterizing the incident, not fixing it. Incident commander role (one person coordinates) keeps the response organized when multiple engineers are involved.

**Mitigation over fix:** The goal during an incident is to stop the bleeding as fast as possible, not to fix the root cause. Rollback a bad deploy. Disable the problematic feature flag. Increase timeouts. Redirect traffic. Then fix the underlying issue from a stable state.

**Communication:** External status page updates during outages. Internal stakeholder communication for significant incidents. Silence is the worst option — it generates speculation and erodes trust.

### Postmortems

A postmortem (or incident review) is the structured analysis of what happened, why, and what we can do to prevent recurrence or improve response.

The non-negotiable principle: **blameless**. Postmortems that result in blame train engineers to hide information and avoid escalation during future incidents — exactly the opposite of what you want. Systems fail, not people. The question is what systemic conditions allowed this failure.

The timeline is the foundation: what happened and when, from first symptom to resolution. Populated from logs, monitoring dashboards, on-call notes, and communication records — not from memory after the fact.

Action items must be concrete, assigned, and time-bounded. "Improve monitoring" is not an action item. "Add a p99 latency alert for the checkout endpoint with a defined threshold by [date]" is an action item. Unowned action items don't get done.

---

## Resilience Patterns

### Circuit breaker

When a downstream service is consistently failing, continuing to call it is wasteful — you're spending resources on calls that won't succeed and adding latency to your response time.

A circuit breaker tracks the failure rate of calls to a dependency. When the failure rate exceeds a threshold, the circuit "trips" — subsequent calls fail immediately without actually calling the downstream service. This gives the downstream time to recover and prevents cascading failures from propagating through the system.

After a configured timeout, the circuit enters "half-open" — it allows a probe request through. If it succeeds, the circuit closes and normal traffic resumes. If it fails, the circuit stays open.

### Bulkhead

The bulkhead pattern isolates different types of requests into separate resource pools, so that a flood of one type can't exhaust resources for another.

Concretely: if your application makes calls to three downstream services, don't share a single thread pool for all three. Give each its own bounded pool. If Service A becomes slow and its pool fills up, requests to Service B and C are unaffected.

### Graceful degradation

Design explicitly for what the system does when a dependency fails. The options are:

- **Return a cached response** (possibly stale, but something rather than nothing)
- **Return a default** (no personalization, no recommendations — a generic but functional response)
- **Skip the feature** (omit the component that required the failing dependency)
- **Return an error** (only when none of the above is possible)

The right choice depends on the criticality of the dependency. A personalization service failing shouldn't produce a 503 — return a generic response instead. A payment processor failing should return a clear error — don't silently succeed with a default.

---

## Disaster Recovery

Disaster recovery is about the system's ability to recover from catastrophic failure — data center outages, regional cloud provider issues, data corruption, ransomware.

Two numbers define your DR requirements:

**RTO (Recovery Time Objective):** How long can the business tolerate the system being down? 4 hours? 1 hour? 15 minutes? This drives how quickly your recovery process must be able to restore service.

**RPO (Recovery Point Objective):** How much data loss is acceptable? If the system goes down and you restore from a backup, how old can that backup be? 1 day? 1 hour? Zero? This drives backup frequency and replication requirements.

**DR strategies, from cheapest to most resilient:**

*Backup and restore:* Automated backups at regular intervals. Restore process takes hours to complete. Lowest cost. Appropriate for non-critical systems or data that changes infrequently.

*Pilot light:* Core infrastructure is pre-provisioned in the DR region but scaled to minimum. DNS, routing, and a skeleton cluster are always running. Scale up in DR takes minutes rather than hours.

*Warm standby:* A scaled-down production-equivalent environment runs continuously in a second region. Traffic can be shifted in minutes. Higher ongoing cost.

*Active-active:* Traffic runs simultaneously in multiple regions. RTO is effectively zero — a region failure just routes traffic away from it. Requires conflict resolution for writes, complex data synchronization, and careful capacity planning. The highest operational cost and complexity.

The key insight: you don't need the same DR tier for every system. Match the RTO/RPO requirement to the criticality. The user-facing checkout flow might need active-active. The internal reporting dashboard might be fine with backup-and-restore.

---

## Interview Q&A

<details>
<summary><strong>Define SLI, SLO, and SLA and explain how they drive architecture decisions</strong> [know cold]</summary>

An SLI is a metric — something you measure. Latency p99, error rate, availability percentage.

An SLO is a target for that metric over a time window. "Error rate below 0.1% per 30 days."

An SLA is a contractual commitment, typically set more loosely than the SLO to create a buffer.

The error budget (1 − SLO) is what makes this actionable. A 99.9% SLO gives you 0.1% of requests — roughly 43 minutes of complete downtime per month — as your budget. If you're spending that budget rapidly, you stop shipping features and focus on reliability. If the budget is healthy, you can accept more deployment risk.

For architecture decisions: a 99.9% SLO is achievable with a single-region, multi-AZ deployment with health checks and quick rollback. A 99.99% SLO (4.3 minutes per month) likely requires active-active multi-region, which is a fundamentally different architecture with very different cost and operational complexity. The SLO is the forcing function for the architectural choice.

</details>

<details>
<summary><strong>What makes a good postmortem?</strong> [know cold]</summary>

A good postmortem produces learning and prevents recurrence. A bad one produces a report that nobody reads and a process that people dread.

The non-negotiable: it must be blameless. If postmortems result in finger-pointing, engineers learn to hide failures, delay escalation, and game the metrics. You get worse incidents with less visibility.

The structure that works: a precise timeline built from monitoring data and logs (not memory), a root cause analysis that asks why repeatedly until you reach a systemic cause (not "human error" — that's never the real answer), and concrete action items with clear owners and dates.

The thing most postmortems miss: the detection gap. How long did the problem exist before the alert fired? How long between the alert and acknowledgement? How long to first customer communication? These numbers often reveal more improvement opportunity than the fix itself.

Sharing postmortems across teams is underrated. An incident that's unique to one team often reveals a vulnerability shared by others. A culture where postmortems are shared (with relevant names anonymized if helpful) makes the whole engineering organization more reliable.

</details>

<details>
<summary><strong>How do you design a system to handle partial failures gracefully?</strong> [common]</summary>

Graceful degradation starts with a deliberate decision at design time: for every dependency, what does the system do if that dependency fails?

The pattern I find most useful is thinking about the "happy path" and the "degraded path" for each feature. If the recommendation service is down, the product page still loads — it just shows popular items instead of personalized ones. If the inventory service is slow, the checkout page shows "limited stock" rather than an exact count. If the notification service fails, the order still completes — the confirmation email gets queued and retried.

The technical mechanisms: circuit breakers to fail fast when a dependency is unhealthy, timeouts on every external call (unbounded waits exhaust resources and cascade failures), fallback responses in the circuit breaker's open state, and stale cache as a fallback for read paths.

The testing mechanism: chaos engineering. Inject dependency failures in staging and verify the system degrades as designed. What I've found: the degraded paths that aren't regularly tested tend to be broken when you actually need them.

</details>

<details>
<summary><strong>Design a disaster recovery strategy for a payment processing system</strong> [hard]</summary>

Payment processing has strict requirements: financial data can't be lost (very low RPO), and extended downtime has direct revenue impact (low RTO). I'd target RTO of 15 minutes and RPO of seconds.

That combination points to active-active multi-region with synchronous replication for the critical financial data.

The payment database uses synchronous replication between regions — every write is confirmed on both sides before the transaction commits. This gives RPO ≈ 0 at the cost of write latency (round-trip to the second region on every write). For payment data, this is the right tradeoff.

Traffic runs in two regions via global load balancing. Under normal operation both regions serve traffic. Requests are routed to the nearest region. If a region becomes unhealthy, the load balancer routes all traffic to the healthy region automatically.

Idempotency is critical here. Payment operations that might be in-flight during a regional failure need to be safely retried. The idempotency key pattern ensures that even if a payment is attempted twice during a failover, it's processed exactly once.

DR testing: monthly failover drills where we actually route all traffic to the secondary region and verify the system operates correctly. DR strategies that aren't tested regularly don't work when you need them.

</details>

<details>
<summary><strong>What is chaos engineering and how do you introduce it safely?</strong> [hard]</summary>

Chaos engineering is the practice of deliberately introducing failures into a system to validate that it behaves as expected under adverse conditions. The goal isn't to break things — it's to find the gaps between how we think the system works and how it actually works, before a real incident reveals them.

The safe introduction process:

Start by defining your hypothesis and your steady state. "We believe the system maintains below 1% error rate when one AZ loses connectivity." Steady state is measured by your SLIs before and during the experiment.

Start small. Run experiments in staging first. In production, start with a very small blast radius — 1% of traffic, one server in one AZ, one non-critical service. Always have an abort mechanism and be ready to use it.

Schedule experiments when your team is present and alert — not at 3am, not during a high-traffic event. GameDay exercises where the team gathers to watch and respond to injected failures are a good format: you learn both about the system's behavior and about your team's response process.

Common starting experiments: kill a random instance, drop traffic to one downstream service, introduce latency on database calls, exhaust connection pool. Each one should either confirm that your resilience patterns work, or reveal a gap worth fixing.

The output isn't a successful experiment where nothing breaks — it's either confirmation that the system handles failure as designed, or a specific finding that goes into the engineering backlog as reliability work.

</details>

---

## Related pages

- [System Design](System-Design) — scalability and fault tolerance patterns
- [Cloud and Infrastructure](Cloud-and-Infrastructure) — deployment, Kubernetes, and infrastructure for reliability
- [Security Architecture](Security-Architecture) — audit logging and incident response intersection with security

---

*[← Security Architecture](Security-Architecture) | [Cloud and Infrastructure →](Cloud-and-Infrastructure)*
