# Cloud and Infrastructure

[← Reliability and Ops](Reliability-and-Ops) | [Home →](Home)

---

## The mental model

Cloud infrastructure has shifted the conversation from "what do we provision?" to "how do we manage complexity?" The number of services, the combinations of them, and the operational surface area have grown enormously. The teams that use cloud infrastructure well treat it as a software engineering problem — version-controlled, tested, automated — not as a set of consoles to click through.

---

## Containers and Kubernetes

### Why containers

Containers solve the "works on my machine" problem by packaging an application and its runtime dependencies together. The same container image that runs in a developer's laptop runs in production — same OS libraries, same configuration, same behavior.

The shift from VMs: containers share the host kernel, which makes them much lighter. A VM includes a full OS; a container might be 50MB. This density improvement means you can run many more workloads per machine, which is why containers and cloud economics work so well together.

**VMs still matter** when you need strong isolation boundaries — running untrusted workloads, multi-tenant environments with security requirements, or when workloads need different operating systems. In practice, containers usually run *inside* VMs in cloud environments (EKS nodes are EC2 instances), so the two aren't mutually exclusive.

### Kubernetes architecture

Kubernetes is an orchestration system — it manages where and how containers run across a cluster of machines.

**Control plane:** The API server is the single point of communication for all cluster operations. etcd stores all cluster state as key-value data — it's the authoritative record of what the cluster should look like. The scheduler assigns pods to nodes based on resource requests, constraints, and affinity rules. The controller manager runs reconciliation loops — ReplicaSet controller ensures the right number of pod replicas are running, Deployment controller manages rolling updates.

**Worker nodes:** The kubelet is the agent on each node — it registers with the API server, watches for pods assigned to its node, and ensures those pods are running. kube-proxy manages network rules on each node. The container runtime (containerd) actually runs the containers.

**The reconciliation loop:** Kubernetes operates by comparing desired state (what's in etcd) to actual state (what's running on nodes) and taking actions to converge them. This is why Kubernetes is self-healing — if a pod crashes, the controller notices the actual count doesn't match desired count and creates a replacement.

### Resource requests and limits

This is where many Kubernetes deployments go wrong.

**Requests** tell the scheduler what the pod expects to use. The scheduler uses requests to find a node with enough available capacity. If you understate requests, the scheduler might put too many pods on a node, and they'll compete for resources.

**Limits** cap what the pod can use. For CPU, hitting the limit causes throttling — the pod is artificially slowed. For memory, hitting the limit causes OOMKill — the pod is killed and restarted.

The subtle problem with CPU limits: a node might have idle CPU, but a pod that's hit its CPU limit will still be throttled. This causes latency spikes that are hard to debug because the node metrics look healthy. In many cases, setting CPU limits is counterproductive — set CPU requests carefully, but omit limits to allow bursting when the node has spare capacity.

Memory limits should equal requests — this guarantees the pod into the "Guaranteed" QoS class and makes it last in line for eviction when the node is under memory pressure.

---

## Serverless

Serverless doesn't mean "no servers" — it means "you don't manage the servers." The cloud provider handles capacity, scaling, and availability. You provide a function and pay for invocations.

**The genuine advantages:**
- No instances to size, patch, or scale manually
- Scales to zero — no traffic, no cost
- Per-invocation pricing is highly cost-effective for low or spiky workloads
- Forces stateless, event-driven design (which is good architecture regardless)

**The genuine limitations:**
- Cold starts — a function that hasn't been invoked recently needs initialization time. Lambda cold starts range from a few hundred milliseconds to several seconds depending on runtime and VPC attachment. For latency-sensitive user-facing requests, this matters.
- Execution time limits — Lambda's maximum is 15 minutes. Long-running processes don't fit.
- Vendor lock-in — serverless APIs are not portable. Migrating from Lambda to GCP Cloud Run requires rewriting the integration layer.
- Debugging is harder — you don't have persistent processes to attach to; you depend on structured logs.

**Where serverless wins decisively:** async event processing (S3 event triggers, SQS queue consumers), scheduled jobs, webhooks and callbacks, API functions with infrequent or spiky traffic, and any workload where the function duration is well under the limit.

**Where containers win:** persistent connections (WebSockets, long-polling), workloads that benefit from warm state across invocations, high-throughput sustained loads where per-invocation pricing would be expensive, and anything requiring specialized hardware (GPUs).

---

## Infrastructure as Code

Infrastructure as Code (IaC) means defining infrastructure in version-controlled, machine-readable files rather than through manual console operations.

**Why it matters:**
- Every infrastructure change is reviewed (pull request), not applied ad-hoc
- Reproducibility — you can spin up an identical environment for staging, testing, or recovery
- Drift detection — the IaC tool can compare what's declared with what actually exists and alert on differences
- Rollback — you can revert infrastructure changes the same way you revert application code

### Terraform practices

**Remote state** is non-negotiable for team environments. Local state files can't be shared safely — you'd overwrite each other's state. State in S3 with DynamoDB locking ensures only one person applies at a time, and the state file survives beyond the operator's laptop.

**Modular structure** — reusable modules for common patterns (VPC, EKS cluster, RDS instance, S3 bucket with standard policies). Modules should be versioned so you can update all environments to a new version deliberately, not accidentally.

**Plan before apply** — always run `terraform plan` and review the output before `terraform apply`. In CI, `plan` runs on every pull request. `apply` only happens after review and merge. No one applies from their local machine in production.

**Policy as code** — tools like OPA/Conftest or Sentinel (Terraform Enterprise) evaluate the plan against security and compliance rules before applying. Common rules: no public S3 buckets, no unrestricted security groups, all resources must have cost allocation tags.

**Secrets** — never put secrets in Terraform code or state. Use `data` sources to reference secrets from Vault or AWS Secrets Manager at apply time. State files are often accessible to the whole team; secrets in state files are secrets that everyone can read.

---

## GitOps

GitOps applies the principles of software development (version control, pull requests, CI/CD) to infrastructure and deployment management. A Git repository is the single source of truth for the desired state of the cluster. A reconciliation agent (ArgoCD, Flux) continuously compares the cluster's actual state to the desired state in Git and applies changes to converge them.

**How this differs from traditional CI/CD:** Traditional CI/CD *pushes* deployments — the pipeline runs commands against the cluster. GitOps *pulls* — the cluster agent fetches desired state from Git and applies it. This makes the cluster the consumer of Git, not a target of external automation.

**Practical benefits:**
- Full audit trail — every change to the cluster is a Git commit with author, timestamp, and diff
- Rollback is `git revert` — not a custom deployment command
- Drift detection is built in — ArgoCD shows you when the cluster has diverged from Git
- Disaster recovery — rebuild the cluster by pointing a new cluster at the same Git repo

**Handling secrets in GitOps:** Secrets can't go into Git in plaintext. Two common approaches: Sealed Secrets (Bitnami) encrypts secrets with a cluster-specific public key; the encrypted secrets can safely live in Git and are decrypted inside the cluster. External Secrets Operator references secrets from an external secrets manager and syncs them into Kubernetes Secrets — the Git repo contains only a reference, not the secret.

---

## Multi-Region Architecture

Running in multiple regions adds significant complexity but provides resilience and reduced latency for global users.

**The cases for multi-region:**
- Regional cloud provider failure (rare but happens — AWS us-east-1 has had notable outages)
- Low-latency access for globally distributed users (a European user hitting a US-only deployment experiences 100-200ms additional latency)
- Data residency requirements (GDPR may require EU user data to stay in EU regions)

**Active-passive:** all traffic goes to the primary region. The secondary region has infrastructure ready but serves no traffic. Failover is manual or triggered by a health check at the global load balancer. Simpler to operate, but during failover there's downtime (time to detect + time to switch traffic).

**Active-active:** traffic runs in both regions simultaneously. A regional failure routes traffic to the healthy region without downtime. Requires solving write conflicts — if two regions accept writes concurrently, how do you handle concurrent updates to the same record? Conflict-free data types, last-write-wins (with careful timestamp handling), or routing writes for the same entity always to the same region (the entity's "home" region).

**Data replication is the hard part.** Asynchronous replication means the secondary region's data is slightly behind the primary. The lag is usually milliseconds to seconds under normal conditions but can grow during network issues. Your RPO must tolerate this lag. Synchronous replication eliminates lag but adds the round-trip latency of the inter-region link to every write — which can be 60-100ms for US-EU replication.

---

## Cost Optimization

Cloud bills grow fast, and the instinct to overprovision is strong ("I don't want the system to be slow"). Cost optimization is a reliability concern too — runaway cloud spend has forced emergency architectural changes under pressure, which is its own reliability risk.

**Right-sizing:** Most workloads are significantly over-provisioned. AWS Compute Optimizer and GCP Recommender analyze actual utilization and suggest smaller instance types. A service running at 10% average CPU utilization is probably 3 sizes too large. The fear of underprovisioning is real, but auto-scaling means you can provision for average load and scale up for peaks.

**Commitment discounts:** Reserved Instances (AWS) and Committed Use Discounts (GCP) offer 30-60% savings for predictable baseline workloads in exchange for a 1-3 year commitment. The baseline (what's always running) should be covered by reservations; variable above the baseline uses on-demand.

**Spot and preemptible instances:** Up to 90% cheaper than on-demand. The catch: these instances can be reclaimed by the cloud provider with short notice (2 minutes for AWS Spot, 30 seconds for GCP Preemptible). Appropriate for fault-tolerant, stateless workloads: batch jobs, CI/CD runners, stateless microservices with graceful shutdown handling, ML training jobs.

**Storage tiers:** Most data gets read infrequently after it's a few days old. S3 Intelligent-Tiering automatically moves data to cheaper storage classes based on access patterns. Glacier for archival data that's accessed rarely — dramatically cheaper, with latency of hours for retrieval.

**FinOps culture:** The most effective cost optimization isn't a one-time audit — it's making cost visible to the teams spending it. Show per-namespace cloud costs in Kubernetes (Kubecost), attribute cloud spend to teams and products, and make engineers feel the cost of the infrastructure they design. When a team sees that their new service's memory settings are costing $10K/month in unused capacity, they fix it.

---

## Interview Q&A

<details>
<summary><strong>Explain Kubernetes resource requests and limits — what goes wrong when they're misconfigured?</strong> [hard]</summary>

Requests tell the scheduler what the pod expects to use — they define the pod's reserved capacity on a node. Limits cap what the pod can actually use.

The scheduler uses requests to place pods: it finds nodes with enough free capacity to honor all scheduled pods' requests. If requests are too low, the scheduler packs too many pods onto a node, and they'll compete for actual resources.

For memory: hitting the limit causes OOMKill — the pod is terminated and restarted. If requests equal limits, the pod is Guaranteed QoS and is last to be evicted when the node is memory-pressured. I set memory limits equal to requests for this reason.

For CPU: hitting the limit causes throttling — the kernel artificially slows the pod's CPU usage. The counterintuitive problem: even when the node has idle CPU, a pod at its limit is still throttled. This causes latency spikes that look inexplicable in the metrics because CPU utilization across the node looks fine. In many cases, I omit CPU limits so pods can burst when capacity is available, while setting CPU requests accurately so scheduling decisions are correct.

The most common misconfiguration I see: requests set to near zero "to let Kubernetes figure it out," which prevents the scheduler from making good placement decisions and leads to noisy-neighbor problems where one pod exhausts node resources and slows all its neighbors.

</details>

<details>
<summary><strong>What is GitOps and how does it differ from a traditional deployment pipeline?</strong> [common]</summary>

In a traditional deployment pipeline, CI/CD pushes changes to the cluster — the pipeline has credentials to the cluster and runs apply commands. The cluster is a passive target.

In GitOps, the cluster is the active party. An agent (ArgoCD, Flux) running inside the cluster watches a Git repository and continuously reconciles the cluster state toward the desired state in Git. The pipeline creates commits to Git; the cluster pulls and applies them.

The operational difference shows in three places:

Audit trail: in GitOps, every cluster change is a Git commit. You know who made the change, when, and what it contained. In a push-based pipeline, the audit trail lives in the CI system's logs, which are often ephemeral.

Rollback: in GitOps, rollback is `git revert` — the same mechanism as reverting application code. The cluster agent picks up the revert commit and undoes the change. In push-based deployments, rollback often requires a separate mechanism or rerunning an old pipeline.

Disaster recovery: if a cluster is lost, you point a new cluster at the same Git repo and the agent rebuilds the desired state. The Git repo is the cluster's source of truth.

</details>

<details>
<summary><strong>Walk me through how you'd approach multi-region for a high-traffic application</strong> [hard]</summary>

I'd start by clarifying the requirements: what's the RTO? What's the RPO? Are there data residency constraints? What's the user distribution geographically?

If the primary goal is resilience (handle a regional cloud failure) and latency is secondary, active-passive with fast failover might be sufficient. Standby infrastructure in a second region, DNS failover, async replication with tolerable lag. Simpler to operate, meaningful cost savings over active-active.

If the primary goal is latency for global users and resilience is also required, active-active. Traffic is routed to the nearest healthy region via Anycast or latency-based DNS. Both regions serve reads and writes.

The write conflict problem is the crux of active-active. My preferred approach for most systems: designate a "home region" per entity based on the partition key. A user's writes always go to their home region. Reads can be served from any region (with acceptable replication lag for non-critical reads, or forced back to the home region for strongly consistent reads). This avoids conflicts by routing writes to a single authoritative location per entity.

For the database: synchronous replication between regions for financial data (RPO ≈ 0, at the cost of inter-region latency on writes). Asynchronous replication for data where some lag is tolerable (user profile updates, analytics events).

I'd also invest heavily in runbook and failover drills. Multi-region architectures fail in subtle ways — untested failover procedures don't work when you need them.

</details>

<details>
<summary><strong>How do you approach cloud cost optimization at scale?</strong> [common]</summary>

Cost optimization at scale is an ongoing discipline, not a one-time project. I think about it in three layers:

Visibility first. You can't optimize what you can't see. Set up cost attribution by team, service, and environment (production vs staging vs dev). Tools like Kubecost for per-namespace Kubernetes costs, or cloud-native cost explorers with tagging strategies. When engineers see the cost of what they're running, they make better decisions.

Quick wins. Right-sizing is the highest-ROI first step — most production workloads are over-provisioned. Compute Optimizer recommendations are worth following. Terminate idle resources: dev environments running 24/7 at full production capacity, old snapshots, unattached volumes.

Structural changes. Reservations for predictable baseline workloads — the machines that are always running should be reserved instances. Spot or preemptible instances for fault-tolerant batch workloads. Storage tier optimization for cold data.

The cultural piece: cost needs to be a first-class metric that teams own, not something the platform team fixes periodically. Monthly cost reviews per service. Setting cost budgets with alerting when they're exceeded. Making engineers feel ownership of the infrastructure cost their services incur.

</details>

<details>
<summary><strong>Containers vs serverless — when do you reach for each?</strong> [common]</summary>

They optimize for different things, so the choice is usually about the workload characteristics rather than a blanket preference.

Serverless wins when: the workload is event-driven (triggered by S3 events, SQS messages, HTTP requests), the traffic is spiky or low-volume (scales to zero is a real cost advantage), and the function completes well within the time limit. Async jobs, webhooks, scheduled tasks, and API endpoints with modest sustained load are all good candidates.

Containers win when: the workload needs persistent connections (WebSockets, gRPC streaming, database connection pools), benefits from warm in-memory state across requests (caches, compiled code), or runs at sustained high throughput where per-invocation pricing would exceed container costs. Anything with strict latency requirements where cold starts are unacceptable also goes in containers.

The decision isn't always binary. A common pattern: container-based services for the core application logic (stateful, persistent, latency-sensitive), serverless functions for the event-driven periphery (processing uploads, handling webhooks, running cleanup jobs). The hybrid approach uses each where it's strongest.

</details>

---

## Related pages

- [Reliability and Ops](Reliability-and-Ops) — SLOs, incident response, and DR strategies for infrastructure
- [Security Architecture](Security-Architecture) — network security, IAM, and secrets in cloud environments
- [System Design](System-Design) — how infrastructure choices affect overall system scalability

---

*[← Reliability and Ops](Reliability-and-Ops) | [Home →](Home)*
