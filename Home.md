<html><head></head><body><h1>Technical Architecture Interview Prep</h1>
<blockquote>
<p>Personal study notes for technical architecture interviews — organized by topic, written in my own words.</p>
</blockquote>
<img width="1440" height="890" alt="image" src="https://github.com/user-attachments/assets/468b7fcd-db3d-46ee-acd3-7263cb6536dc" />

<hr>
<h2>What this wiki covers</h2>
<p>This is my running reference for architecture interview preparation. Each page goes deep on one topic area — the core concepts, the tradeoffs that actually matter, and the questions I've encountered or expect to encounter.</p>
<p>The goal isn't to memorize answers. It's to build enough of a mental model that I can reason through unfamiliar problems in real time.</p>
<hr>
<h2>Pages</h2>

Topic | What it covers
-- | --
System Design | Scalability, CAP theorem, estimation, load balancing, async vs sync
Design Patterns | SOLID, DDD, CQRS, Saga, Event Sourcing, Hexagonal architecture
Data Architecture | SQL vs NoSQL, sharding, caching, replication, OLAP, CDC
APIs and Integration | REST, gRPC, GraphQL, event-driven, service mesh, rate limiting
Security Architecture | Zero trust, OAuth/OIDC, secrets management, threat modeling
Reliability and Ops | SLOs, observability, chaos engineering, disaster recovery
Cloud and Infrastructure | Kubernetes, serverless, IaC, GitOps, multi-region, cost


<hr>
<h2>How I use this</h2>
<ul>
<li>Each page has a <strong>concepts</strong> section (the mental model), a <strong>tradeoffs</strong> section (what interviewers actually probe), and a <strong>Q&amp;A</strong> section (questions I've practiced)</li>
<li>Questions marked <code>[hard]</code> are senior/principal level — deeper technical depth expected</li>
<li>Questions marked <code>[common]</code> appear frequently across companies</li>
<li>Questions marked <code>[know cold]</code> are foundational — fumbling these signals a gap</li>
</ul>
<hr>
<h2>Interview mindset</h2>
<p>A few things I've learned about how architecture interviews actually work:</p>
<p><strong>Define before designing.</strong> The fastest way to go wrong is jumping to a solution before you've nailed the problem. Interviewers watch whether you ask about scale, latency targets, consistency requirements, and team constraints before drawing boxes.</p>
<p><strong>Tradeoffs over answers.</strong> There's rarely a single right answer. What matters is whether you can articulate <em>why</em> a choice makes sense given the constraints — and what you're giving up.</p>
<p><strong>Know your limits honestly.</strong> Saying "I haven't implemented that, but here's how I'd think through it" is far better than bluffing. Interviewers can tell.</p>
<p><strong>The boring stuff matters.</strong> Monitoring, rollback strategy, data migration — the operational reality of a design is often where the real architectural thinking shows.</p>
<hr>
<p><em>Last updated: 2026 | <a href="https://github.com/srivalligade04">srivalligade04</a></em></p></body></html># Technical Architecture Interview Prep

> Personal study notes for technical architecture interviews — organized by topic, written in my own words.

---

## What this wiki covers

This is my running reference for architecture interview preparation. Each page goes deep on one topic area — the core concepts, the tradeoffs that actually matter, and the questions I've encountered or expect to encounter.

The goal isn't to memorize answers. It's to build enough of a mental model that I can reason through unfamiliar problems in real time.

---

## Pages

| Topic | What it covers |
|---|---|
| [[System Design](https://claude.ai/chat/System-Design)](System-Design) | Scalability, CAP theorem, estimation, load balancing, async vs sync |
| [[Design Patterns](https://claude.ai/chat/Design-Patterns)](Design-Patterns) | SOLID, DDD, CQRS, Saga, Event Sourcing, Hexagonal architecture |
| [[Data Architecture](https://claude.ai/chat/Data-Architecture)](Data-Architecture) | SQL vs NoSQL, sharding, caching, replication, OLAP, CDC |
| [[APIs and Integration](https://claude.ai/chat/APIs-and-Integration)](APIs-and-Integration) | REST, gRPC, GraphQL, event-driven, service mesh, rate limiting |
| [[Security Architecture](https://claude.ai/chat/Security-Architecture)](Security-Architecture) | Zero trust, OAuth/OIDC, secrets management, threat modeling |
| [[Reliability and Ops](https://claude.ai/chat/Reliability-and-Ops)](Reliability-and-Ops) | SLOs, observability, chaos engineering, disaster recovery |
| [[Cloud and Infrastructure](https://claude.ai/chat/Cloud-and-Infrastructure)](Cloud-and-Infrastructure) | Kubernetes, serverless, IaC, GitOps, multi-region, cost |

---

## How I use this

- Each page has a **concepts** section (the mental model), a **tradeoffs** section (what interviewers actually probe), and a **Q&A** section (questions I've practiced)
- Questions marked `[hard]` are senior/principal level — deeper technical depth expected
- Questions marked `[common]` appear frequently across companies
- Questions marked `[know cold]` are foundational — fumbling these signals a gap

---

## Interview mindset

A few things I've learned about how architecture interviews actually work:

**Define before designing.** The fastest way to go wrong is jumping to a solution before you've nailed the problem. Interviewers watch whether you ask about scale, latency targets, consistency requirements, and team constraints before drawing boxes.

**Tradeoffs over answers.** There's rarely a single right answer. What matters is whether you can articulate *why* a choice makes sense given the constraints — and what you're giving up.

**Know your limits honestly.** Saying "I haven't implemented that, but here's how I'd think through it" is far better than bluffing. Interviewers can tell.

**The boring stuff matters.** Monitoring, rollback strategy, data migration — the operational reality of a design is often where the real architectural thinking shows.

---

*Last updated: 2026 | [[srivalligade04](https://github.com/srivalligade04)](https://github.com/srivalligade04)*
