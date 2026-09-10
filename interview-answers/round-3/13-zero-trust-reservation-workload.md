# 13 — Zero Trust & Microsegmentation on the Reservation Workload

> The reservation workload (part of the broader platform) with Zero Trust and microsegmentation
> applied at EVERY level. Uses accurate wording: GDD/Rates/Seamless are separate BACKEND SERVICES
> on their own EC2, calling each other over HTTP/REST via an internal ALB, secured by security
> groups. mTLS / service mesh is noted as the Zero Trust ENHANCEMENT, not claimed.

**Vocabulary:** the whole thing = the **platform**; what's shown = the **reservation workload**
(one capability); presentation/business/data = its **tiers**; GDD/Rates/Seamless = **backend
services** (distributed, not claimed as microservices).

---

## THE FULL DIAGRAM — ZERO TRUST + MICROSEGMENTATION AT EVERY LEVEL

```
                              User (browser / mobile app)
                                       │  HTTPS (TLS 1.2+)  ◀── [SEC] encrypt in transit
                                       ▼
                             ┌───────────────────┐
                             │  Route 53 (DNS)    │
                             └─────────┬─────────┘
                                       │ HTTPS
                                       ▼
                             ┌───────────────────┐
                             │  CloudFront (CDN)  │  ◀── [SEC] WAF (L7 filtering)
                             │  + WAF + Shield    │  ◀── [SEC] Shield (DDoS)
                             └─────────┬─────────┘      # verify explicitly at edge
                                       │ HTTPS
        ┌══════════════════════════════▼════════════════════════════════════┐
        ║  NETWORK ACCOUNT (Infrastructure OU)  ◀── [SEC] SCP guardrails on OU  ║
        ║                                                                      ║
        ║   ┌──── CENTRALIZED INGRESS VPC ────────────────────────────┐       ║
        ║   │  PUBLIC SUBNETS (AZ-a,b)                                 │       ║
        ║   │   • Public ALB (L7) — TLS TERMINATION (ACM)             │       ║
        ║   │       ◀── [SEC] SG: allow 443 from internet ONLY        │       ║
        ║   │   • authENTICATION at ALB (Cognito / OIDC)              │       ║
        ║   │       ◀── [SEC] "who are you?" verified here            │       ║
        ║   │   • AWS Network Firewall — ingress inspection (IDS/IPS) │       ║
        ║   │       ◀── [SEC] NACL: subnet-level allow/deny           │       ║
        ║   └────────────────────────┬─────────────────────────────────┘       ║
        ║                            │ (re-encrypt HTTPS) via TGW               ║
        ║                    ┌───────▼───────┐                                 ║
        ║                    │ Transit Gateway│  ◀── [SEC] TGW ROUTE TABLES:    ║
        ║                    │     (hub)      │      ingress→workload only;     ║
        ║                    │                │      workloads CANNOT reach     ║
        ║                    │                │      each other (segmentation)  ║
        ║                    └───────┬───────┘  ◀── [SEC] appliance mode        ║
        ║                            │  east-west inspected via Network Firewall║
        └════════════════════════════┼══════════════════════════════════════════┘
                                     │  (cross-account TGW attachment)
        ┌════════════════════════════▼══════════════════════════════════════════┐
        ║  WORKLOAD ACCOUNT — RESERVATION WORKLOAD (Workloads-Prod OU)           ║
        ║  ◀── [SEC] separate account = HARD isolation · SCP guardrails          ║
        ║                                                                        ║
        ║   ┌──── WORKLOAD VPC (spoke) — PRIVATE ONLY (no public entry) ─┐       ║
        ║   │                                                            │       ║
        ║   │  ┌─ PRESENTATION TIER (private, 2 AZ) ─────────────────┐   │       ║
        ║   │  │  Internal ALB (L7)                                  │   │       ║
        ║   │  │    ◀── [SEC] SG: allow ONLY from ingress VPC / TGW  │   │       ║
        ║   │  │       ▼  HTTP (post-TLS-termination)                │   │       ║
        ║   │  │  website · Mobile API · DLS  (EC2 in ASG)           │   │       ║
        ║   │  │    ◀── [SEC] Presentation-SG: inbound ONLY from     │   │       ║
        ║   │  │        Internal ALB SG                              │   │       ║
        ║   │  │    ◀── [SEC] IAM role: least-privilege (this tier)  │   │       ║
        ║   │  └───────────────────┬──────────────────────────────────┘   │       ║
        ║   │        HTTP/REST     │ (calls to business tier)             │       ║
        ║   │  ┌─ BUSINESS TIER (private, 2 AZ) ─────────────────────┐   │       ║
        ║   │  │  Internal ALB  ◀── HTTP/REST routing + health checks│   │       ║
        ║   │  │       ▼                                             │   │       ║
        ║   │  │  Reservation Service (EC2 in ASG)                   │   │       ║
        ║   │  │     │ HTTP/REST (via internal ALB + private DNS)    │   │       ║
        ║   │  │     ├──▶ GDD      (EC2 in ASG)  ─ backend service   │   │       ║
        ║   │  │     ├──▶ Rates    (EC2 in ASG)  ─ backend service   │   │       ║
        ║   │  │     └──▶ Seamless (EC2 in ASG)  ─ backend service   │   │       ║
        ║   │  │    ◀── [SEC] Business-SG: inbound ONLY from         │   │       ║
        ║   │  │        Presentation-SG                              │   │       ║
        ║   │  │    ◀── [SEC] EACH backend service: own SG (only     │   │       ║
        ║   │  │        accepts from allowed callers) + own IAM role │   │       ║
        ║   │  │    ◀── [SEC] (optional) NACL between tier subnets   │   │       ║
        ║   │  │    ◀── [SEC-ENHANCEMENT] mTLS / service mesh for     │   │       ║
        ║   │  │        identity-based service-to-service auth        │   │       ║
        ║   │  └──────────┬───────────────────────┬───────────────────┘   │       ║
        ║   │   writes    │                       │ publish event         │       ║
        ║   │  (SQL/TLS)  ▼                       ▼                       │       ║
        ║   │  ┌─ DATA TIER (isolated private, 2 AZ) ┐  ┌─ SNS topic ──┐  │       ║
        ║   │  │ Oracle: primary + read replicas      │  └──┬───┬───┬──┘  │       ║
        ║   │  │  ◀── [SEC] Data-SG: inbound ONLY from │     ▼   ▼   ▼    │       ║
        ║   │  │      Business-SG (nothing else)       │  SQS+DLQ (each)  │       ║
        ║   │  │  ◀── [SEC] encrypted at rest (KMS)    │     ▼   ▼   ▼    │       ║
        ║   │  │  ◀── [SEC] creds in Secrets Manager   │  EC2 worker      │       ║
        ║   │  │  ◀── [SEC] NO internet route at all   │  consumers       │       ║
        ║   │  └────────────────────────────────────────┘  ◀── [SEC] own  │       ║
        ║   │                                            SG + own IAM role │       ║
        ║   └──────────────────────────────────────────────────────────────┘       ║
        ║                                                                        ║
        ║  [SEC] Continuous verification & visibility (assume breach):           ║
        ║    GuardDuty · CloudTrail · VPC Flow Logs · Config · Dynatrace          ║
        ║  [SEC] Data protection: KMS (at rest) · ACM/TLS (in transit) everywhere ║
        └════════════════════════════════════════════════════════════════════════┘
```

---

## WHERE THE SECURITY COMES IN — LEVEL BY LEVEL

### Level 1 — Edge (verify explicitly, reject early)
- **WAF** on CloudFront — filter malicious L7 requests (SQLi, XSS, bad IPs)
- **Shield** — DDoS protection
- **TLS everywhere** — encrypt in transit from the viewer inward

### Level 2 — Account boundaries (macro-segmentation, hard isolation)
- **Separate accounts** (Network vs Workload) — strongest isolation boundary; a breach in one
  workload account can't touch another
- **SCP guardrails** per OU — controls even account admins can't override

### Level 3 — Network segmentation (Transit Gateway)
- **TGW route tables** — the reservation workload VPC can reach ingress/shared services but is
  **physically unroutable to other workload VPCs**
- **Appliance mode** on the TGW attachment — symmetric routing so the stateful firewall sees
  both directions
- **Network Firewall** — east-west inspection between VPCs (IDS/IPS)

### Level 4 — VPC / subnet segmentation
- **Workload VPC is private-only** — no public entry; ingress arrives via the centralized ingress
  VPC over TGW
- **NACLs** — stateless subnet-level allow/deny between tiers
- **Isolated data subnets** — no internet route at all

### Level 5 — Tier-to-tier microsegmentation (security groups referencing each other) ★ core
Each tier only accepts from the one above — nothing can skip a layer:
```
Internet ─▶ Public ALB SG        (443 from internet)
         ─▶ Internal ALB SG      (from ingress / TGW only)
         ─▶ Presentation SG      (from Internal ALB SG only)
         ─▶ Business SG          (from Presentation SG only)
         ─▶ Data SG              (from Business SG only)
```
The database only accepts from the business tier — identity-by-security-group, not IP.

### Level 6 — Service-to-service (within the business tier) — WHERE mTLS FITS
- **GDD, Rates, Seamless are separate backend services**, each on its own EC2 in an ASG.
- The Reservation service calls them **synchronously over HTTP/REST** via the **internal ALB**,
  with service discovery via **private DNS (Route 53 private hosted zone)**.
- **[SEC] Each backend service has its own security group** (accepts only from allowed callers)
  **and its own IAM role** — segmentation down to the individual service. This is **network-based
  trust**: "I trust this call because it came from the business-tier security group."

**★ This is exactly where mTLS comes in — the service-to-service (east-west) layer:**
```
Reservation Service  ◀──mTLS──▶  GDD
                     ◀──mTLS──▶  Rates
                     ◀──mTLS──▶  Seamless
```
- **Regular (one-way) TLS** = only the client verifies the server's identity (encryption + server
  auth).
- **mTLS (mutual)** = BOTH sides present certificates and verify each other — the Reservation
  service proves it's the Reservation service, AND GDD proves it's GDD.
- **Why it matters (Zero Trust):** it shifts trust from **network position** (security-group-
  based) to **verified identity** (certificate-based). Even if an attacker gained network access,
  they couldn't call GDD without a valid cert. "Don't trust based on where you sit on the network
  — verify identity explicitly on every call, even internal ones."
- **[SEC-ENHANCEMENT] In this setup, service-to-service was secured by security groups, NOT
  mTLS.** mTLS is the Zero Trust enhancement, typically delivered via a **service mesh** (AWS App
  Mesh / Istio) that **automatically issues, injects, and rotates certificates** for every service
  — so you get mTLS everywhere without each service managing certs manually.

> Accurate wording: these are **distributed backend services, not full microservices** — they're
> independently deployed on their own instances, but I don't claim the full microservices pattern
> (per-service data stores, etc.).

> mTLS also appears elsewhere (broader awareness): **API Gateway** mTLS for partner/B2B API client
> auth, **ALB** mTLS for client authentication — any high-trust boundary needing BOTH sides
> authenticated, not just encryption. In THIS architecture, the relevant spot is service-to-
> service in the business tier.

### Level 7 — Identity & access (least privilege)
- **Cognito / OIDC authentication** at the ALB — "who are you?" verified before entry
- **Per-tier and per-service IAM roles** — least privilege; each component does only what it needs
- **Short-lived credentials** — no long-lived keys

### Level 8 — Data protection
- **KMS** — encryption at rest (Oracle, EBS, SQS, SNS)
- **ACM / TLS** — encryption in transit at every hop
- **Secrets Manager** — DB credentials, never hardcoded

### Level 9 — Continuous verification & "assume breach"
- **GuardDuty** — threat detection
- **CloudTrail** — audit every API call
- **VPC Flow Logs** — network traffic visibility
- **Config** — compliance / drift detection
- **Dynatrace** — application-level observability

---

## ZERO TRUST PILLARS → WHERE APPLIED

| Zero Trust pillar | Where it's enforced here |
|---|---|
| **Verify explicitly** | WAF/Shield at edge, Cognito/OIDC at ALB, (enhancement) mTLS between services |
| **Least privilege** | Per-tier + per-service IAM roles, scoped security groups |
| **Microsegmentation** | SG-to-SG chain, TGW route isolation, NACLs, separate accounts |
| **Assume breach** | Network Firewall east-west inspection, isolated data tier, GuardDuty |
| **Continuous verification** | GuardDuty, CloudTrail, VPC Flow Logs, Config |
| **Data protection / encrypt everywhere** | KMS at rest, TLS every hop, Secrets Manager |

---

## HOW THE BACKEND SERVICES TALK (accurate)

```
   ┌─ BUSINESS TIER (private, 2 AZ) ──────────────────────────┐
   │  Internal ALB  ◀── HTTP/REST routing + health checks     │
   │       ▼                                                   │
   │  Reservation Service (EC2 in ASG)                         │
   │       │  HTTP/REST (via internal ALB + private DNS)       │
   │       ├──▶ GDD      (EC2 in ASG)   ─ backend service      │
   │       ├──▶ Rates    (EC2 in ASG)   ─ backend service      │
   │       └──▶ Seamless (EC2 in ASG)   ─ backend service      │
   │                                                           │
   │  [SEC] each service: own Security Group (only accepts     │
   │        from allowed callers) + own IAM role               │
   │  [SEC-ENHANCEMENT] mTLS / service mesh (identity-based     │
   │        service-to-service auth) = the Zero Trust next step │
   └────────────────────────────────────────────────────────────┘
```

---

## CRISP INTERVIEW LINE

**On "where does mTLS come in?":**
> "mTLS comes in at the service-to-service layer — between the Reservation service and its
> backend services, GDD, Rates, and Seamless. In my setup that traffic was secured by security
> groups, which is network-based trust. mTLS is the Zero Trust enhancement: both services present
> certificates and mutually verify identity, so trust is based on *who* the service is, not
> *where* it sits on the network. In practice you'd deliver that through a service mesh that
> automatically manages and rotates the certificates, rather than one-way TLS or security groups
> alone."

**On the whole design:**
> and filter. Account separation gives hard isolation with SCP guardrails — macro-segmentation.
> Transit Gateway route tables make the reservation workload VPC unroutable to other workloads,
> with Network Firewall inspecting east-west. Inside the workload VPC, security groups reference
> each other so each tier only accepts from the one above — the database only from the business
> tier — and NACLs add subnet-level defense. GDD, Rates, and Seamless are separate backend
> services on their own EC2, called by the Reservation service over HTTP/REST via the internal
> ALB; each has its own security group and IAM role, so segmentation goes down to the service.
> The Zero Trust enhancement there would be mTLS or a service mesh for mutual auth. Identity is
> Cognito or OIDC at the ALB with least-privilege, short-lived IAM roles per component.
> Everything's encrypted — KMS at rest, TLS in transit — and GuardDuty, CloudTrail, Flow Logs,
> and Config give continuous verification, assuming breach. No implicit trust at any layer."

---

## ONE-LINE TAKEAWAY

**Zero Trust + microsegmentation on the reservation workload, layer by layer: edge (WAF/Shield/
TLS) → account isolation (separate accounts + SCPs) → TGW route isolation + Network Firewall
east-west → private-only VPC + NACLs → SG-to-SG tier chain (DB only from business) → per-backend-
service SG + IAM (mTLS/mesh as the enhancement) → Cognito/OIDC + least-privilege short-lived IAM →
KMS/TLS/Secrets Manager → GuardDuty/CloudTrail/Flow Logs/Config. GDD/Rates/Seamless are separate
backend services on EC2 talking HTTP/REST via the internal ALB, secured by security groups. No
implicit trust at any layer.**
