# 12 — 3-Tier → Event-Driven Evolution (Diagnosed with Dynatrace)

> The strongest version of the modernization story: built a clean 3-tier, migrated more load to
> cloud, hit timeouts, used Dynatrace to trace the hops, found TWO root causes (non-critical work
> on the critical path + a single Oracle DB saturated by reads), and fixed both — decoupled to
> event-driven + added Oracle read replicas. Evidence-driven, two distinct fixes, trap-proof.

**Answers:** "Tell me about a system you evolved" / "A performance problem you diagnosed and
fixed" / "How do you use observability?" / "An architecture decision driven by real data."

---

## THE STORY (45-second spoken version)

> "I built the platform as a clean 3-tier on EC2 — presentation and business tiers as instances
> in Auto Scaling groups behind the load balancers, Oracle on EC2 — and it worked well. As we
> migrated more load onto the cloud, we started seeing timeouts. Instead of guessing, I used
> Dynatrace to trace requests across every hop and find exactly which layers were the problem. It
> surfaced two things: non-critical work — notifications, audit, analytics — running
> synchronously inside the booking transaction, and the Oracle database as a single processing
> point saturated by read-heavy queries. So I fixed both at the root: I decoupled the
> non-critical work into an event-driven model — SNS fan-out to per-consumer SQS queues with EC2
> workers polling them — so it stopped blocking the critical path, and I added read replicas to
> Oracle to offload reads from the primary. That cleared the timeouts and let us scale with the
> load. The key was
> diagnosing with real data rather than assuming — two different bottlenecks needed two different
> fixes, one architectural and one about database scaling."

---

## THE ARC

```
Phase 1: Clean 3-tier — worked well for the initial load
   │
Trigger: migrated more load to cloud → timeouts under higher volume
   │
Diagnosis: Dynatrace traced every hop → found TWO root causes
   │           (1) non-critical work sync on the booking path
   │           (2) single Oracle DB saturated by read-heavy queries
   │
Phase 2: TWO fixes, matched to the two causes
           (1) decouple non-critical work → event-driven (SNS + SQS)
           (2) Oracle read replicas → offload reads from primary
```

Framing: Phase 1 was right for the original load. The bottlenecks only appeared *as scale grew*.
I evolved on evidence (Dynatrace), not guesswork — and two different problem classes needed two
different solutions.

---

## BEFORE — Synchronous 3-Tier (production-grade, multi-level LB)

```
                                   User (browser / mobile app)
                                            │  HTTPS (TLS 1.2+)
                                            ▼
                                  ┌───────────────────┐
                                  │  Route 53 (DNS)    │  # latency/geo routing, health checks
                                  └─────────┬─────────┘
                                            │ HTTPS
                                            ▼
                                  ┌───────────────────┐
                                  │  CloudFront (CDN)  │  # edge cache static; TLS to viewer
                                  │  + WAF + Shield    │  # L7 filtering + DDoS at edge
                                  └─────────┬─────────┘
                                            │ HTTPS (re-encrypt to origin)
                                            ▼
                                  ┌───────────────────┐
                                  │  S3 (static assets)│  # site/JS/CSS/images via OAC
                                  └─────────┬─────────┘
                                            │ HTTPS (dynamic requests only)
        ┌═══════════════════════════════════▼═══════════════════════════════════════┐
        ║  VPC (multi-AZ)                                                              ║
        ║   ┌──── PUBLIC SUBNETS (AZ-a, AZ-b) ─────────────────────────┐              ║
        ║   │  Internet-facing ALB (L7)                                 │              ║
        ║   │    # SSL/TLS TERMINATION here (ACM cert)                  │              ║
        ║   │    # WAF attached; HTTPS in → HTTP to targets             │              ║
        ║   │  NAT Gateway (per AZ)   # outbound for private tiers      │              ║
        ║   └────────┼──────────────────────────────────────────────────┘              ║
        ║            │ HTTP (inside VPC) / or re-encrypt HTTPS                          ║
        ║            ▼                                                                 ║
        ║   ┌──── PRESENTATION TIER — private (AZ-a, AZ-b) ────────────┐              ║
        ║   │  website · Mobile App API · DLS                           │              ║
        ║   │  (EC2 instances in an Auto Scaling Group)                 │              ║
        ║   └────────┬───────────────────────────────────────────────────┘              ║
        ║            │ HTTPS/HTTP (REST service calls)                                  ║
        ║            ▼                                                                 ║
        ║   ┌──── INTERNAL ALB (L7) ────┐  # private; can re-terminate TLS,            ║
        ║   └────────┬────────────────────┘  # health-checked routing to services      ║
        ║            ▼                                                                 ║
        ║   ┌──── BUSINESS TIER — private (AZ-a, AZ-b) ────────────────┐              ║
        ║   │  Reservation Services                                     │              ║
        ║   │  (EC2 app servers in an Auto Scaling Group per service)   │              ║
        ║   │     ├─ HTTP/REST ─▶ GDD                                    │              ║
        ║   │     ├─ HTTP/REST ─▶ Rates                                  │              ║
        ║   │     └─ HTTP/REST ─▶ Seamless   (all SYNCHRONOUS calls)     │              ║
        ║   │                                                            │              ║
        ║   │   ⚠ ALL inline & SYNC before responding to user:          │              ║
        ║   │     • commit booking (critical)                           │              ║
        ║   │     • email/SMS · partner notify · audit · analytics      │              ║
        ║   │       (non-critical — but still blocking the response)    │              ║
        ║   └────────┬───────────────────────────────────────────────────┘              ║
        ║            │ SQL over TLS (JDBC)  — ⚠ ALL to a SINGLE primary                 ║
        ║            ▼                                                                 ║
        ║   ┌──── DATA TIER — isolated private (AZ-a, AZ-b) ───────────┐              ║
        ║   │  Oracle on EC2  # Multi-AZ: primary + standby (Data Guard)│              ║
        ║   │  ⚠ single processing point — read-heavy queries saturate  │              ║
        ║   │     the primary under load                                │              ║
        ║   └────────────────────────────────────────────────────────────┘              ║
        ║                                                                             ║
        ║  Observability: Dynatrace APM (traces every hop) · CloudWatch ·             ║
        ║    CloudTrail · VPC Flow Logs                                                ║
        ║  Security: SG chain ALB→Pres→intALB→Biz→Oracle · IAM · Secrets Manager ·     ║
        ║    KMS · ACM                                                                 ║
        └═════════════════════════════════════════════════════════════════════════════┘

   ⚠ As load migrated to cloud → TIMEOUTS. Dynatrace traced the hops and
     found TWO causes: (1) non-critical work sync on the booking path,
     (2) single Oracle primary saturated by reads.
```

## AFTER — Event-Driven + Oracle Read Replicas (production-grade)

```
                                   User (browser / mobile app)
                                            │  HTTPS (TLS 1.2+)
                                            ▼
                                  ┌───────────────────┐
                                  │  Route 53 (DNS)    │  # health-check failover, routing
                                  └─────────┬─────────┘
                                            │ HTTPS
                                            ▼
                                  ┌───────────────────┐
                                  │  CloudFront (CDN)  │  # edge cache static; TLS to viewer
                                  │  + WAF + Shield    │  # L7 filtering + DDoS
                                  └─────────┬─────────┘
                                            │ HTTPS
                                            ▼
                                  ┌───────────────────┐
                                  │  S3 (static assets)│  # via CloudFront (OAC)
                                  └─────────┬─────────┘
                                            │ HTTPS (dynamic only)
        ┌═══════════════════════════════════▼═══════════════════════════════════════┐
        ║  VPC (multi-AZ)                                                              ║
        ║   ┌──── PUBLIC SUBNETS (AZ-a, AZ-b) ─────────────────────────┐              ║
        ║   │  Internet-facing ALB (L7)                                 │              ║
        ║   │    # SSL/TLS TERMINATION (ACM) + WAF; HTTPS in→HTTP out    │              ║
        ║   │  NAT Gateway (per AZ)   # outbound for private tiers      │              ║
        ║   └────────┼──────────────────────────────────────────────────┘              ║
        ║            │ HTTP / re-encrypt HTTPS                                          ║
        ║            ▼                                                                 ║
        ║   ┌──── PRESENTATION TIER — private (AZ-a, AZ-b) ────────────┐              ║
        ║   │  website · Mobile App API · DLS                           │              ║
        ║   │  (EC2 instances in an Auto Scaling Group)                 │              ║
        ║   └────────┬───────────────────────────────────────────────────┘              ║
        ║            │ HTTPS/HTTP (REST)                                                ║
        ║            ▼                                                                 ║
        ║   ┌──── INTERNAL ALB (L7) ────┐  # private, health-checked routing           ║
        ║   └────────┬────────────────────┘                                            ║
        ║            ▼                                                                 ║
        ║   ┌──── BUSINESS TIER — private (AZ-a, AZ-b) ────────────────┐              ║
        ║   │  Reservation Services                                     │              ║
        ║   │  (EC2 app servers in an Auto Scaling Group)               │              ║
        ║   │    (1) commit booking ───────────┐  (sync, CRITICAL)      │              ║
        ║   │    (2) respond to user ✅          │  # confirmed now       │              ║
        ║   │    (GDD · Rates · Seamless via internal ALB, HTTP/REST)   │              ║
        ║   └──────────────┬──────────────────┼───────────────────────────┘              ║
        ║       (3) publish event             │ writes (SQL/TLS)                        ║
        ║             │                        ▼                                        ║
        ║             │        ┌──── DATA TIER — Oracle on EC2 (2 AZ) ────┐            ║
        ║             │        │  PRIMARY  ◀── writes                       │           ║
        ║             │        │     │ (Data Guard replication)             │           ║
        ║             │        │     ├─▶ READ REPLICA 1  ◀── reads (NEW)    │           ║
        ║             │        │     └─▶ READ REPLICA 2  ◀── reads (NEW)    │           ║
        ║             │        │  # reads offloaded from primary;           │           ║
        ║             │        │  # read-after-write queries → primary      │           ║
        ║             │        └────────────────────────────────────────────┘           ║
        ║             ▼                                                                 ║
        ║     ┌───────────────┐   # pub/sub fan-out (one event → many)                 ║
        ║     │  SNS topic     │                                                        ║
        ║     │ "BookingCreated"│                                                       ║
        ║     └──┬───┬───┬───┬──┘                                                       ║
        ║        │   │   │   └───────────────┐                                         ║
        ║     ┌──▼─┐┌─▼─┐┌─▼──┐            ┌─▼──┐   # per-consumer queue + DLQ          ║
        ║     │SQS ││SQS││SQS │            │SQS │                                       ║
        ║     │+DLQ││+DLQ││+DLQ│            │+DLQ│                                       ║
        ║     └─┬──┘└─┬─┘└─┬──┘            └─┬──┘                                       ║
        ║       ▼     ▼    ▼                 ▼                                          ║
        ║   ┌───────┐┌──────┐┌─────────┐┌────────┐  # consumers: EC2 workers            ║
        ║   │Notif. ││Partner││Analytics││Audit   │  # polling SQS (ASG scales on        ║
        ║   │(EC2 w)││(EC2 w)││(EC2 w)  ││(EC2 w) │  # queue depth); idempotent          ║
        ║   └───────┘└───┬──┘└─────────┘└────────┘                                      ║
        ║        │       │ (HTTPS out via NAT → external partner APIs)                  ║
        ║        └──▶ DynamoDB  # idempotency / dedupe store (event IDs)                ║
        ║                                                                             ║
        ║  Observability: Dynatrace APM (hop tracing) · CloudWatch (queue depth +      ║
        ║    DLQ alarms) · CloudTrail · X-Ray · VPC Flow Logs                          ║
        ║  Security: SG chain · IAM · Secrets Manager · KMS · ACM                      ║
        ║  Releases: Blue/Green (safe deploys, instant rollback)                       ║
        └═════════════════════════════════════════════════════════════════════════════┘

   ✅ FIX 1 (architectural): critical booking commits synchronously → user
      confirmed immediately; non-critical work published to SNS, fanned out
      to per-consumer SQS queues, processed independently.
   ✅ FIX 2 (DB scaling): Oracle read replicas offload read-heavy queries
      from the primary; read-after-write queries still hit the primary.
   Decoupling: temporal · load · failure.  Timeouts cleared; scales with load.
```

---

## THE TWO ROOT CAUSES → TWO FIXES (the core of the story)

| Root cause (found via Dynatrace) | Type | Fix |
|---|---|---|
| Non-critical work running synchronously on the booking path | Architectural / coupling | Decouple → event-driven (SNS fan-out + SQS consumers) |
| Single Oracle primary saturated by read-heavy queries | Database scaling | Add read replicas; route reads to replicas, writes to primary |

**Say this:** "They were two different classes of problem, so they needed two different
solutions — one architectural, one about database scaling. A read replica wouldn't have fixed the
coupling, and decoupling wouldn't have fixed the read saturation."

---

## HTTPS / TLS / SERVICE-CALL NOTES (for the diagram)

- **HTTPS end to end at the edge:** viewer→CloudFront and CloudFront→origin over TLS.
- **SSL/TLS termination at the internet-facing ALB** using an **ACM** certificate; WAF attached
  there. Traffic inside the VPC is HTTP, or **re-encrypted to HTTPS** for sensitive/PCI paths.
- **Internal ALB** can re-terminate TLS for east-west if required.
- **Business-tier service calls** (Reservation → GDD/Rates/Seamless) are **HTTP/REST**, routed
  via the internal ALB.
- **DB connections**: SQL over TLS (JDBC) — before: all to the single primary; after: writes to
  primary, reads to replicas.
- **Partner consumer** makes **outbound HTTPS** calls to external partner APIs via the NAT
  gateway.

---

## KEY FRAMING POINTS (senior signals)

1. **Diagnosis over guessing** — "I used Dynatrace to trace the actual hops, not assume where
   the problem was. The data told me it was two things." Lead with this; it's the differentiator.
2. **Two problem classes, two fixes** — architectural decoupling vs database scaling. Right fix
   for the right problem.
3. **Critical stays synchronous** — the booking the user waits on is never async; only
   non-critical work is decoupled. (Trap-proof.)
4. **Evolved on evidence** — bottlenecks appeared *as load migrated*, so they weren't day-one
   problems. Not rework — evolution.

---

## FOLLOW-UP Q&A

**"Why didn't you build this earlier?"**
> "You build for the requirements in front of you. The 3-tier was right and simpler for the
> initial load; an event-driven layer and read replicas upfront would've been premature
> complexity solving problems we didn't have yet. These bottlenecks only appeared as we migrated
> more load to the cloud, and Dynatrace showed me exactly what they were. Over-engineering early
> is as much a mistake as under-engineering — I add complexity when the data justifies it."

**"What if an async step fails after you told the user success?"**
> "The booking is valid — it's committed synchronously. Non-critical steps retry via SQS with
> backoff; persistent failures go to a DLQ and alarm. These are non-critical, so a delayed
> partner sync or audit write doesn't invalidate the booking. Anything the booking's validity
> depends on stays synchronous."

**"Why read replicas — what if writes were the bottleneck?"**
> "Dynatrace showed it was read-heavy — searches, availability, pricing reads saturating the
> primary while writes were a smaller share. Replicas offload exactly that. If writes had been
> the bottleneck I'd have looked at sharding, write optimization, or caching. I matched the fix
> to the data."

**"Replication lag / stale reads?"**
> "For read-heavy, latency-tolerant queries — availability browsing, search — slight lag is
> acceptable. Read-after-write queries, like confirming the booking you just made, I kept on the
> primary. I routed reads by their consistency needs, not blindly to replicas."

**"Why SNS+SQS not EventBridge?"**
> "SNS+SQS for simple high-throughput fan-out to internal consumers. EventBridge when I need
> content-based routing, filtering, schema registry, or SaaS integration. For pure fan-out this
> is leaner."

**"Why SQS per consumer, not one shared queue?"**
> "Independence — each consumer processes at its own rate, fails independently, scales
> independently, and has its own DLQ. A shared queue would recouple them."

**"How do you prevent duplicates?"**
> "Idempotent consumers keyed on the event ID via DynamoDB. SQS is at-least-once, so idempotency
> is essential."

**"Why EC2 and not containers (ECS/EKS)?"**
> "At the time, EC2 with Auto Scaling groups was the right, proven choice — the team knew it, it
> met the requirements, and it fit a lift-and-shift migration onto the cloud. Containers would
> have added orchestration complexity we didn't need yet. If I were modernizing further,
> containerizing onto ECS or EKS is the natural next step — better density, faster and more
> consistent deploys, and portability. But EC2 was the right level of complexity for where we
> were. EC2-first, containers-later is itself a sensible evolution path — it maps to rehost then
> replatform in the 6 Rs."

---

## ONE-LINE TAKEAWAY

**Built a clean 3-tier on EC2 (presentation + business tiers as EC2 instances in Auto Scaling
groups behind the load balancers, Oracle on EC2); as we migrated more load to cloud we hit
timeouts; used Dynatrace to trace the hops and found two root causes — non-critical work
synchronous on the booking path, and a single Oracle primary saturated by reads. Two fixes:
decoupled non-critical work into an event-driven model (SNS fan-out → per-consumer SQS + DLQ,
idempotent EC2 workers polling the queues), and added Oracle read replicas (reads→replicas,
writes + read-after-write→primary). TLS terminated at the ALB via ACM, multi-level LB (Route 53 →
CloudFront → public ALB → internal ALB), blue/green releases. Diagnose with data; two problem
classes need two fixes; critical path stays synchronous. EC2-first, containers-later (ECS/EKS) is
the natural next step — rehost then replatform.**
