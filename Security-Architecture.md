# Security Architecture

[← APIs and Integration](APIs-and-Integration) | [Reliability and Ops →](Reliability-and-Ops)

---

## The mental model

Security architecture is about **reducing the blast radius of a breach**, not just preventing entry. The assumption that drives good security design is that attackers will get in — through a misconfigured service, a compromised credential, a supply chain vulnerability. The design question is: when that happens, what can they reach?

This "assume breach" mindset leads to very different architectural decisions than a perimeter defense mindset. You can't just build a strong outer wall and trust everything inside it.

---

## Zero Trust

Zero trust means no implicit trust based on network location. A request from inside your data center gets the same scrutiny as a request from the public internet. Every request is authenticated, authorized, and logged — regardless of where it comes from.

The shift this requires:

**Every service has an identity.** In the old model, traffic on the internal network was trusted because only internal services could reach it. In zero trust, each service has a cryptographic identity (a certificate) and proves it on every connection using mutual TLS. Even if an attacker gets onto the internal network, they can't impersonate a service without its private key.

**Access is least-privilege by default.** Services get exactly the permissions they need and nothing more. A service that reads user profiles has no business writing to the payment table. This is enforced at the policy level (service mesh policies, IAM policies) not by convention.

**Nothing is assumed to stay healthy.** Short token lifetimes, frequent re-authentication, anomaly detection. A compromised credential that's valid for 15 minutes causes much less damage than one valid for 30 days.

**Microsegmentation.** Services can only communicate with the services they're supposed to communicate with. A service mesh policy that says "only the API gateway can call the auth service" means a compromised internal service can't enumerate the whole network.

---

## Authentication and Authorization

### OAuth 2.0 and OpenID Connect

OAuth 2.0 is an authorization framework — it lets a user grant a third party limited access to a resource on their behalf without sharing credentials. It produces access tokens that the third party uses to make API calls.

OpenID Connect (OIDC) is an identity layer on top of OAuth 2.0. It adds ID tokens (JWTs with user identity claims) so the application can know *who* the user is, not just that they've authorized access.

**Authorization Code with PKCE** is the correct flow for browser and mobile applications. The user is redirected to the identity provider, authenticates, and is redirected back with an authorization code. The app exchanges the code for tokens. PKCE (Proof Key for Code Exchange) prevents interception attacks — even if the code is stolen, it can't be exchanged without the code verifier that only the legitimate client holds.

**Client Credentials** is the machine-to-machine flow. No user involved — a service authenticates with its client ID and secret (or a certificate) and gets a token representing itself. Used for service-to-service calls, background jobs, and any automated process.

**Refresh tokens** allow getting new access tokens without re-authenticating the user. Store them securely (httpOnly cookies, not localStorage) and rotate them on each use — if you detect a refresh token being reused, it's likely been stolen.

### JWT security

JWTs are the common token format. Three things that go wrong:

**Algorithm confusion.** The `alg` header in the JWT tells the verifier how it was signed. Attackers have exploited implementations that accept `alg: none` (no signature) or that confuse symmetric and asymmetric algorithms. Always explicitly specify the accepted algorithm in your verifier — never accept whatever the token claims.

**Lack of revocation.** JWTs are self-contained — verification doesn't require a server call. This is their performance advantage, but it also means a stolen JWT is valid until it expires. Short expiry (15 minutes for access tokens) limits the damage window. For immediate revocation, maintain a token blocklist in Redis — check on every request.

**Sensitive data in payload.** JWT payloads are base64-encoded, not encrypted. Anyone with the token can decode the payload without knowing the signing key. Don't store PII, sensitive roles, or anything that shouldn't be visible to the bearer.

### RBAC vs ABAC

**Role-Based Access Control (RBAC):** Permissions are grouped into roles; roles are assigned to users. Simple, predictable, easy to audit. "Admin" can do everything; "Editor" can modify content; "Viewer" can read. Works well when permission categories are well-defined and stable.

The limit: RBAC can't express "user can only edit their own records" — that's a resource-level permission that depends on context.

**Attribute-Based Access Control (ABAC):** Policies evaluate attributes of the request subject (who), the resource (what), the action (how), and the environment (when, where). Can express any permission rule, including resource-level ownership. The policy might say: "A user can edit a record if their user ID matches the record's owner_id field, and the record status is not 'archived'."

**Open Policy Agent (OPA)** is the common tool for ABAC at scale. Policies are written in Rego (a declarative language), stored separately from application code, and evaluated via a sidecar or API call. The decoupling means security policies can be updated without redeploying the application.

---

## Secrets Management

Every application has secrets: database passwords, API keys, signing keys, TLS certificates. How you manage these is a significant security surface.

### What not to do

- Secrets in source code (even in private repos — repos get compromised, employees leave)
- Secrets in environment variable files checked into version control (`.env` files)
- Secrets baked into container images (images get pushed to registries, registries get breached)
- Secrets in Terraform state (state files are often stored in S3 and accessible to many people)

### The right approach

**Use a secrets manager.** HashiCorp Vault, AWS Secrets Manager, GCP Secret Manager, Azure Key Vault. These provide: access control (only services with the right IAM policy or Vault policy can read a secret), audit logging (every access is recorded), versioning (rotate secrets without downtime), and automatic rotation for supported services.

**Dynamic secrets** are the gold standard. Rather than storing a static database password, Vault generates a unique, short-lived database credential for each service instance. The credential expires after the lease duration. If one service is compromised, the blast radius is limited to one ephemeral credential.

**Inject at runtime.** Secrets should arrive in the application at startup via environment variables, Kubernetes secrets (mounted as a volume or environment), or a secrets manager SDK call — never baked in at build time.

---

## Encryption

### In transit

TLS 1.2 minimum, TLS 1.3 preferred. The common mistake: terminating TLS at the load balancer and running plaintext on the internal network. This means anyone on the internal network (or with access to network infrastructure) can read your internal traffic. Terminate TLS at the application, or use a service mesh to enforce mTLS between every service pair.

### At rest

Volume encryption (AWS EBS encryption, GCP CMEK) protects against physical media theft or unauthorized storage access. It doesn't protect against a compromised application that has permission to read the volume.

Application-level encryption protects individual sensitive fields (PII, payment card numbers, health records). The application encrypts before writing, decrypts after reading. Even if the database is compromised, the data is ciphertext without the application's key.

### Key management

Encryption is only as strong as the key management. The principles:

- Never store keys alongside the data they encrypt
- Use a Hardware Security Module (HSM) backed key management service (AWS KMS, GCP Cloud KMS) — private keys never leave the HSM
- Use envelope encryption: a Data Encryption Key (DEK) encrypts the data; a Key Encryption Key (KEK) in the KMS encrypts the DEK. Only the KEK never leaves the KMS.
- Rotate keys regularly; old DEKs should be re-encrypted with the new KEK

---

## Threat Modeling

Threat modeling is the practice of identifying security risks before code is written. The best time to fix a security flaw is when it's a design decision, not after it's in production.

**STRIDE** is the standard framework:
- **Spoofing** — can an attacker impersonate a legitimate user or service?
- **Tampering** — can an attacker modify data in transit or at rest?
- **Repudiation** — can a bad actor perform an action and deny it later?
- **Information disclosure** — can sensitive data be exposed to unauthorized parties?
- **Denial of service** — can an attacker make the service unavailable?
- **Elevation of privilege** — can an attacker gain permissions they shouldn't have?

**The process:** draw a data flow diagram of the system. Identify trust boundaries — places where data crosses from a less-trusted zone to a more-trusted one. For each component and each data flow crossing a boundary, enumerate STRIDE threats. Rate each by severity (probability × impact). Define mitigations.

The output is a prioritized backlog of security work, not a perfect secure system. The goal is to find the highest-risk gaps before an attacker does.

---

## Supply Chain Security

Software supply chain attacks have become a significant threat vector. The log4shell vulnerability showed that a flaw in a deeply transitive dependency can affect nearly every Java application in the world.

**SBOM (Software Bill of Materials):** An inventory of all software components in a build — direct dependencies, transitive dependencies, versions, and licenses. Enables rapid response to newly disclosed vulnerabilities: "do any of our services use log4j version X?"

**Dependency scanning:** Automated tools (Dependabot, Snyk, OWASP Dependency-Check) check your dependency tree against known vulnerability databases. Run in CI and fail the build on critical CVEs. Review and merge dependency update PRs promptly — delay creates accumulating risk.

**Image signing and verification:** Sign container images at build time (Cosign/Sigstore). Enforce signature verification at deploy time (Kyverno admission controller in Kubernetes). This prevents a compromised registry from serving a malicious image to your cluster.

**Minimal base images:** Start from distroless or Alpine base images. Fewer installed packages means fewer potential vulnerabilities. A container that only contains your application binary and its runtime dependencies has a dramatically smaller attack surface than one based on a full Ubuntu image.

---

## Interview Q&A

<details>
<summary><strong>What is zero trust and how does it differ from perimeter security?</strong> [common]</summary>

Perimeter security draws a hard boundary around the internal network and trusts everything inside it. This worked reasonably well when "inside" meant a physical corporate network. It fails for cloud workloads, remote work, and sophisticated attackers who can operate from inside the perimeter once they've compromised one endpoint.

Zero trust starts from "assume breach" — assume the attacker is already inside, and design so that compromise of one service or credential gives them as little as possible.

In practice this means: every service authenticates to every other service (mTLS, workload identity via SPIFFE), access is granted by explicit policy not by network location, credentials are short-lived and rotated frequently, and every access is logged and anomaly-detected.

The operational challenge is that zero trust is harder to implement than perimeter security. Services need identities. Policies need to be defined and maintained. Certificates need to be rotated. A service mesh like Istio handles a lot of this automatically — mTLS and policy enforcement without application code changes — which makes zero trust operationally feasible at scale.

</details>

<details>
<summary><strong>Walk me through OAuth 2.0 flows and when to use each</strong> [common]</summary>

OAuth 2.0 has several flows (called grant types) designed for different client types.

**Authorization Code with PKCE** is the right flow for any client that runs in an environment you don't fully control — browser apps, mobile apps. The user authenticates with the identity provider directly (not through your app), minimizing credential exposure. PKCE prevents code interception attacks by binding the authorization request to the token exchange.

**Client Credentials** is for machine-to-machine. A service authenticates with its own identity (client ID + secret, or a certificate) to get a token. No user involved. This is how microservices authenticate to each other, how batch jobs authenticate to APIs.

**Resource Owner Password Credentials (ROPC)** allows collecting username/password directly. It's deprecated for most uses because it requires the client to handle credentials — defeating the point of delegated authentication. Only appropriate for highly trusted first-party clients, and only when OIDC federation isn't available.

OIDC adds the ID token on top of OAuth 2.0 — the ID token tells you *who* the user is (their identity claims), while the access token tells you *what they're authorized to do*. Always use OIDC when you need user identity, not just authorization.

</details>

<details>
<summary><strong>How do you handle secrets in a Kubernetes environment?</strong> [hard]</summary>

Kubernetes Secrets are the built-in mechanism, but they have significant limitations: by default they're stored as base64-encoded strings in etcd (not encrypted), and they're accessible to anyone with the right RBAC permissions on the cluster.

For production, I'd combine Kubernetes Secrets with an external secrets manager:

**External Secrets Operator (ESO)** syncs secrets from AWS Secrets Manager, GCP Secret Manager, or Vault into Kubernetes Secrets automatically. The application reads from the Kubernetes Secret (standard practice), but the source of truth is the external secrets manager with its access controls and audit logging.

**Vault Agent Injector** mounts Vault secrets directly into pod filesystems as files, without ever touching Kubernetes Secrets. The pod reads secrets from a mounted path. Vault handles lease renewal and rotation.

For etcd encryption: enable encryption at rest for etcd using AWS KMS or GCP KMS as the encryption provider. This protects against etcd backup leakage.

The underlying principle: secrets should be managed by a system purpose-built for secrets, with fine-grained access control, audit logging, and rotation support — not ad-hoc in config files or environment variables.

</details>

<details>
<summary><strong>What is threat modeling and how do you run it on a new feature?</strong> [hard]</summary>

Threat modeling is structured reasoning about how a feature could be abused or compromised, done at design time before any code is written.

My process for a new feature:

First, draw the data flow diagram — all the services involved, data stores, external systems, and trust boundaries. A trust boundary is any place where data crosses from one security context to another: internal service to public API, user request to backend, backend to database.

Second, walk through STRIDE for each component and each data flow: Can someone spoof an identity here? Can data be tampered with in transit? Can a user deny having performed an action? Can unauthorized parties read this data? Can someone cause denial of service? Can someone escalate their privileges?

Third, rate each identified threat by likelihood and impact. Focus effort on high-likelihood, high-impact findings.

Fourth, define specific mitigations for the top threats: authentication mechanism, encryption in transit, input validation, authorization check, audit log. Assign these as concrete engineering tasks.

The output isn't a security report — it's a backlog of security requirements that get implemented alongside the feature, not after.

</details>

<details>
<summary><strong>How would you secure a microservices architecture end to end?</strong> [hard]</summary>

I think about this in layers:

**Edge:** API gateway with TLS termination (clients connect via HTTPS). Rate limiting, bot detection, WAF rules. API key or OAuth token validation at the gateway before anything reaches internal services.

**Service-to-service:** mTLS between every service pair, enforced by a service mesh. Each service has a certificate issued by a private CA (Vault PKI, SPIFFE). Services authenticate each other on every connection — a compromised service can't impersonate another one.

**Authorization:** OPA or service-mesh-level authorization policies define which services can talk to which. A service that handles user profiles shouldn't be able to call payment APIs. Deny by default, allow by explicit policy.

**Secrets:** all secrets in Vault or a cloud secrets manager. Dynamic short-lived credentials for database access. No long-lived passwords. Every secret access is logged.

**Data:** TLS in transit everywhere. Application-level encryption for sensitive fields at rest. Keys in KMS. Encryption keys never in the same storage as the data they protect.

**Observability:** every request carries a trace ID that propagates through all services. Every authentication failure, authorization denial, and unusual access pattern is logged to a SIEM. Anomaly detection on access patterns.

The goal of each layer: limit what an attacker can do after they've compromised one thing.

</details>

---

## Related pages

- [APIs and Integration](APIs-and-Integration) — OAuth flows for API access, API security patterns
- [System Design](System-Design) — how zero trust affects service communication design
- [Cloud and Infrastructure](Cloud-and-Infrastructure) — IAM, network security groups, cloud-level security

---

*[← APIs and Integration](APIs-and-Integration) | [Reliability and Ops →](Reliability-and-Ops)*
