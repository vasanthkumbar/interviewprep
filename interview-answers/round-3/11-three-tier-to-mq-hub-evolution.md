# 11 — Igoner refer to next one - 3-Tier → MQ Hub Evolution (Reservation Platform)

> The narrative arc: built a clean 3-tier platform first, production peaks exposed the
> synchronous mainframe dependency, then evolved it to an MQ hub model. Uses the real component
> layout. Frame Phase 1 as the correct starting point, not a mistake — evolution driven by
> evidence, not rework.

**Answers:** "Tell me about a system you designed and evolved" / "A modernization you led" /
"How did you handle cascading failures / peak load?" / "Describe an architecture decision driven
by real data."

---

## THE NARRATIVE ARC

```
Phase 1: Built a solid 3-tier platform (right for the requirements)
   │
Phase 2: Production peaks exposed the synchronous mainframe dependency
   │
Phase 3: Evolved to an MQ hub model (decoupled, resilient) — surgically
```

Key framing: Phase 1 wasn't wrong — it was the sensible starting design. Production reality
revealed a *specific* bottleneck (the synchronous mainframe coupling), and I evolved
deliberately rather than over-engineering upfront.

---

## PHASE 1 — THE ORIGINAL 3-TIER

```
┌─────────────────────────────┐
│ Presentation Tier           │
│                             │
│ website (e.g. brand.com)    │
│ Mobile App                  │
│ DLS (delivery layer)        │
└─────────────┬───────────────┘
              │  (synchronous)
              ▼
┌─────────────────────────────┐
│ Business Tier               │
│                             │
│ GDD                         │
│ Rates                       │
│ Seamless                    │
│ Reservation Services        │
└─────────────┬───────────────┘
              │  (synchronous)
              ▼
┌─────────────────────────────┐
│ Data Tier                   │
│                             │
│ Oracle                      │
│ Mainframe (DB2 / Txn Engine)│
└─────────────────────────────┘
```

### Tier breakdown
- **Presentation Tier** — the customer entry points: website, mobile app, and **DLS** (the
  delivery/front-end layer). What the user hits.
- **Business Tier** — the core services running the booking logic: **GDD, Rates, Seamless,
  Reservation Services.** Each a service in the business logic layer.
- **Data Tier** — the systems of record: **Oracle** (relational data) and the **Mainframe**
  running **DB2 / the transaction engine** (core reservation processing).

### How it worked (all synchronous)
Every customer request flowed top to bottom, and **every tier waited on the one below in real
time**:
```
User → Presentation (DLS/web/mobile)
     → Business Tier (GDD/Rates/Seamless/Reservation Services)
     → Data Tier (Oracle + Mainframe DB2/Txn Engine)
   ...and the response had to come all the way back before the user saw anything.
```

### AWS placement (real stack)
- Presentation + Business tiers → **AWS** (EC2/ECS in private subnets, behind an ALB;
  CloudFront + WAF at the edge; Route 53 for DNS).
- **Oracle** → on **EC2** (Multi-AZ, primary + standby), in isolated private subnets.
- **Mainframe** → external system of record, reached from the Business Tier over **Direct
  Connect / VPN**.

### Why this was the right start
Clean separation of concerns, each tier scaling independently, integrating the existing Oracle
and mainframe systems of record. For normal load, it performed well.

---

## THE PROBLEM — synchronous coupling to the mainframe

At production peaks (seasonal spikes, partner/OTA surges), a pattern emerged:

```
Business Tier ──SYNC──▶ Mainframe (DB2/Txn Engine)
      │                     │
      │  (blocks waiting on the mainframe)
      ▼
Under load the mainframe couldn't keep up — batch windows, limited
connection capacity, latency — so:
   • Business-tier threads BLOCKED waiting on the mainframe
   • Latency cascaded up to the Presentation Tier → to customers
   • Slow searches, timeouts, retry storms, thread exhaustion
   • One slow dependency degraded the ENTIRE booking flow
```

Diagnosis: **the 3-tier structure was fine; the synchronous coupling to the mainframe was the
weak point.** Many operations hitting the mainframe didn't need to be in the customer's
real-time path.

---

## PHASE 2 — EVOLVED TO THE MQ HUB MODEL

```
┌─────────────────────────────┐
│ Presentation Tier           │
│  website · Mobile App · DLS  │
└─────────────┬───────────────┘
              │ (sync — fast)
              ▼
┌─────────────────────────────┐
│ Business Tier               │
│  GDD · Rates · Seamless ·    │
│  Reservation Services        │
└──────┬───────────────┬───────┘
       │ (sync-fast)    │ (ASYNC — publish, don't block)
       ▼                ▼
┌──────────────┐  ┌─────────────────────────────┐
│ Data Tier     │  │  MQ HUB LAYER          (NEW) │
│  Oracle       │  │  (Amazon MQ / IBM MQ / SQS)  │
│  (fast path)  │  │  buffer · persistence · DLQ  │
└──────────────┘  │  · retries                   │
                  └──────────────┬───────────────┘
                                 │ consumed at mainframe's own rate
                                 ▼
                  ┌─────────────────────────────┐
                  │  Consumer / Bridge Tier (NEW)│
                  │  (ECS / Lambda workers,       │
                  │   idempotent)                 │
                  └──────────────┬───────────────┘
                                 │ (Direct Connect / VPN)
                                 ▼
                  ┌─────────────────────────────┐
                  │  Mainframe (DB2 / Txn Engine) │
                  │  consumes steadily,           │
                  │  never saturated              │
                  └─────────────────────────────┘
```

### What changed
1. **Business Tier no longer calls the mainframe synchronously** — it **publishes a message to
   the MQ hub** and returns fast.
2. **MQ hub inserted** between the Business Tier and the mainframe (Amazon MQ if lifting IBM MQ,
   or SQS if modernizing) — it **buffers** requests.
3. **Consumer/bridge tier added** (ECS/Lambda workers) — consumes from MQ and delivers to the
   mainframe **at the mainframe's own controlled rate** over Direct Connect/VPN.
4. **Oracle stayed synchronous** for the critical, fast data path — only the **mainframe
   dependency** went async, because that was the actual bottleneck.

### Components added in Phase 2
- **MQ hub** — Amazon MQ / IBM MQ / SQS, with **persistence**, **dead-letter queue (DLQ)**,
  **retry policies**.
- **Consumer/bridge tier** — ECS/Lambda workers, **idempotent** processing (safe reprocessing
  for financial transactions).
- **Monitoring** — CloudWatch on **queue depth** (early warning the mainframe is falling
  behind) + alarms.
- **Blue/green deployment** — for the business and consumer tiers; safe releases + instant
  rollback.
- Everything from Phase 1 stays: Route 53, CloudFront, WAF, ALB, NAT, Oracle on EC2 Multi-AZ,
  IAM, Secrets Manager, KMS, ACM, CloudWatch/CloudTrail.

### What it solved
```
Business Tier ──publish──▶ MQ Hub ──consume at own rate──▶ Consumer ──▶ Mainframe
      │                      │
      │ (does NOT block)      │ (buffers spikes; holds messages safely
      ▼                       │  during batch windows / outages)
   returns fast               ▼
                        Mainframe processes steadily, never saturated
```
- Spikes absorbed by the queue → mainframe never overwhelmed.
- Mainframe slow/down (batch window) → messages **wait safely**, not fail the user.
- Business Tier **decoupled** → no cascading latency from the mainframe.
- **No lost transactions** — persistence + DLQ + idempotency.

---

## BEFORE vs AFTER

| Aspect | Phase 1 (Synchronous 3-Tier) | Phase 2 (MQ Hub Model) |
|---|---|---|
| Business → Mainframe | Synchronous, blocking | Async via MQ hub |
| Traffic spikes | Hit mainframe directly, saturate | Absorbed by the queue |
| Mainframe slow/down | Cascades to users (timeouts) | Messages wait safely |
| Business Tier | Blocked on mainframe latency | Decoupled, returns fast |
| Oracle (data) | Synchronous | Synchronous (unchanged — fast path) |
| Reliability | Retry storms, thread exhaustion | Persistence, DLQ, idempotency, retries |
| Releases | Higher risk | Blue/green, instant rollback |
| Failure mode | Cascading failure | Isolated, graceful degradation |

---

## THE KEY FRAMING POINTS (what makes it land)

1. **Phase 1 was right for its context** — clean 3-tier, correct starting design. Not a mistake.
2. **Diagnosed before changing** — mapped the flow, found the synchronous mainframe coupling as
   the root cause. Precise, evidence-based.
3. **Evolved surgically** — kept the 3-tier structure, kept Oracle synchronous as the fast path;
   inserted one thing (the MQ hub) targeting the actual bottleneck. "Changed how the mainframe
   was invoked, not whether."
4. **Made async safe** — DLQ, persistence, idempotency, retries, because these are financial
   transactions. Shows you understand your own solution's trade-offs.

### The "why not build it with MQ from day one?" answer (maturity test)
> "You build for the requirements in front of you. A clean 3-tier met the needs and was simpler
> to build, operate, and reason about — adding a queue upfront would have been premature
> complexity without evidence. When production load showed the mainframe coupling was the real
> bottleneck, I evolved deliberately. Over-engineering early is as much a mistake as
> under-engineering — I add complexity when the data justifies it."

---

## AWS MAPPING

| Layer | AWS |
|---|---|
| Presentation (web/mobile/DLS) | Route 53 → CloudFront + WAF → ALB → EC2/ECS |
| Business Tier (GDD/Rates/Seamless/Reservation) | EC2/ECS/EKS (private subnets) |
| MQ hub | **Amazon MQ** (lift IBM MQ) / **SQS** (modernize) + DLQ |
| Consumer/bridge | **ECS / Lambda** (auto-scale on queue depth), idempotent |
| Oracle | **EC2** (Multi-AZ, Data Guard) |
| Mainframe | External via **Direct Connect / VPN**; deeper modernization → **AWS Mainframe Modernization** |
| Observability | CloudWatch (queue depth) + CloudTrail + X-Ray |
| Releases | CodeDeploy / native blue/green |

---

## 60-SECOND INTERVIEW VERSION

> "I first built our reservation platform as a clean 3-tier: a presentation tier — website,
> mobile app, and DLS — a business tier with GDD, Rates, Seamless, and Reservation Services, and
> a data tier of Oracle plus the mainframe running DB2 and the transaction engine. Presentation
> and business tiers ran in AWS, Oracle on EC2, and the mainframe was reached over Direct
> Connect. It worked well under normal load. But at peak, the synchronous calls to the mainframe
> became the bottleneck — the business tier blocked on mainframe latency and batch windows,
> cascading timeouts and retry storms up to customers. The structure was fine; the synchronous
> mainframe coupling was the weak point. So I evolved it: I inserted an MQ hub — Amazon MQ or SQS
> — between the business tier and the mainframe, with a consumer tier of ECS or Lambda workers
> delivering to the mainframe at its own rate. The business tier now publishes and returns fast;
> the queue absorbs spikes and holds messages safely through batch windows, with persistence,
> DLQ, idempotency, and retries so nothing's lost. Oracle stayed synchronous as the fast data
> path — I only decoupled the mainframe, the real bottleneck — and I added blue/green for safe
> releases. That eliminated cascading failures, absorbed peak load, and cut customer latency,
> while still integrating the same mainframe. And the 3-tier wasn't a mistake — it was right for
> the initial requirements; I evolved it when production data showed the specific bottleneck,
> rather than over-engineering upfront."

---

## ONE-LINE TAKEAWAY

**Phase 1: 3-tier — Presentation (web/mobile/DLS) → Business (GDD/Rates/Seamless/Reservation) →
Data (Oracle + Mainframe DB2/Txn), all synchronous. Problem: synchronous mainframe calls blocked
and cascaded under peak load. Phase 2: inserted an MQ hub (Amazon MQ/SQS) + consumer tier
(ECS/Lambda) between business tier and mainframe — publish-and-return, queue buffers spikes and
survives batch windows, with persistence/DLQ/idempotency/retries; Oracle stayed synchronous as
the fast path. Surgical decoupling of the one real bottleneck + blue/green for safe releases.
Framing: 3-tier was right to start; evolved on evidence, not over-engineered upfront.**
