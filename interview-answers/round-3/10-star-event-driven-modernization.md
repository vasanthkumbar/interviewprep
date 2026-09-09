# 10 — STAR Story: Modernizing a Synchronous Platform with Event-Driven Architecture

> A generic, reusable STAR story for "tell me about a modernization / resiliency / architecture
> decision you led." Scrubbed of company specifics — swap in your own numbers where noted.

**Answers:** "Tell me about a system you modernized" / "A time you improved resiliency or
scalability" / "Describe an architecture decision you led" / "How have you handled cascading
failures or peak load?"

---

## THE ONE-PARAGRAPH SUMMARY

A customer-facing reservation/transaction platform was heavily **synchronous** — every request
fanned out to multiple downstream systems that all had to respond in real time. During peak
traffic, one slow dependency caused latency, timeouts, cascading failures, and retry storms.
I led an assessment, separated **critical from non-critical** work, and introduced an
**event-driven architecture** with asynchronous messaging, queue buffering for spikes, and
reliability controls (retries, dead-letter queues, idempotent consumers). I also added
**blue/green deployments** for safe releases. The result: cascading failures eliminated, peak
traffic absorbed, customer-facing latency reduced, and far lower operational and release risk.

ALSO Add, i reviewed response times at each layer, after this is fixed, i saw a scope in db layer, where single server was handling all the load with high response times, i tweaked the db layer to have multiple read instances and hence fast serving, with all this business was placed in front pages. 

---

## SITUATION

A high-volume, customer-facing platform handling shop/book/rent-style transactions. The
architecture was heavily **synchronous** — a chain where every request required multiple
downstream systems to respond in real time:

```
Web Channel
   │
Reservation API
   │
Pricing → Inventory → Customer → Reservation Engine → Mainframe
```

During seasonal peaks, third-party traffic spikes, and partner surges, latency from **any**
downstream dependency immediately hit customer-facing response times. Symptoms:

- Slow searches, request timeouts
- Cascading failures, excessive thread blocking
- Large retry storms, reduced resiliency

**A single slow dependency could degrade the entire transaction flow.**

---

## TASK

As the lead engineer, I was asked to find the bottlenecks causing instability and propose a
more scalable architecture that would:

- Reduce dependency coupling
- Improve resiliency
- Absorb traffic spikes
- Minimize customer-facing timeouts
- Support future cloud scalability

…while **maintaining integration with the existing backend systems** (no rip-and-replace).

---

## ACTION

### 1. End-to-end flow analysis
Mapped every synchronous dependency across the transaction journey and identified operations
that **did not need immediate processing** — confirmations, notifications, audit logging,
downstream partner updates, analytics, and enrichment. These were being executed *inside* the
customer transaction unnecessarily.

### 2. Segmented critical vs non-critical
```
CRITICAL PATH (must complete before response):
   Availability lookup → selection → pricing validation → record creation

NON-CRITICAL PATH (can complete later):
   Emails · partner notifications · analytics · audit updates
```

### 3. Introduced event-driven architecture
Instead of the API synchronously calling every service, the API completes the critical booking
and **publishes an event**; consumers process independently and asynchronously:

```
Reservation API → create booking → publish event
                                        │
                                        ▼
                                   Message bus/queue
                                        │
        ┌───────────────┬───────────────┼───────────────┐
        ▼               ▼               ▼               ▼
   Notification     Analytics       Reporting        Partner
     Service         Service         Service         Updates
```

Consumers fail/scale independently — a slow analytics consumer no longer affects the booking.

### 4. Added buffering for peak loads
Asynchronous queues absorb bursts; consumers process at a controlled rate:

```
1000 req/sec → Queue → consumers process steadily
```

The queue absorbs spikes, preventing sudden backend saturation.

### 5. Added reliability controls
- Retry policies
- Dead-letter queues (DLQ)
- Message persistence
- **Idempotent consumers** (safe reprocessing)
- Monitoring dashboards + automated alerting

Improved observability and reduced manual intervention during incidents.

### 6. Introduced blue/green deployments
Partnered with platform teams for blue/green release patterns — validate a new release on
Green, promote traffic when confident, near-instant rollback if not.

```
Production traffic → switcher → Blue (current) / Green (new, validated first)
```

---

## RESULT

- **Reliability** — eliminated multiple cascading-failure scenarios; reduced downstream
  dependency impact.
- **Scalability** — absorbed large traffic spikes without overwhelming backends.
- **Performance** — reduced end-user response times by removing unnecessary blocking work from
  the critical path.
- **Operations** — better monitoring/observability; fewer surge-related incidents.
- **Deployment safety** — faster, lower-risk releases with rapid rollback via blue/green.

**Strategic outcome:** moved from a tightly coupled synchronous architecture toward a scalable,
event-driven, cloud-native-aligned model.

> _Swap in real metrics where you have them — e.g., "cut p95 booking latency from X to Y,"
> "absorbed N× peak traffic," "reduced surge incidents by Z%." Concrete numbers land harder._

---

## THE THREE-DECISION SPINE (the "what made it hard")

1. **Critical vs non-critical split — the key insight.** The win wasn't the tech, it was
   realizing most downstream work didn't need to be in the customer's transaction. "I moved
   everything off the critical path that didn't need to be on it."
2. **Async without losing reliability.** Decoupling risks losing messages/ordering, so I added
   DLQs, persistence, and idempotent consumers. "Asynchronous doesn't mean fire-and-forget — I
   made it durable and safely retryable."
3. **Keep the backends, change the flow.** No rip-and-replace of the mainframe/legacy systems —
   I changed *how* they were invoked, not *whether*. "I modernized the flow while preserving the
   integrations the business depended on."

---

## AWS MAPPING (if asked "how would you build this on AWS?")

| Component | AWS service |
|---|---|
| Event/message bus | **EventBridge** (routing) / **SNS** (fan-out) |
| Queue buffering | **SQS** (with DLQ) |
| Consumers | **Lambda** / **ECS**/**EKS** services |
| Streaming (if ordered, high-volume) | **Kinesis** / **MSK** |
| Idempotency store | **DynamoDB** (dedupe keys) |
| Observability | **CloudWatch** + **X-Ray** |
| Blue/green | **CodeDeploy** / native ECS blue/green / weighted routing |

> "On AWS I'd publish booking events to EventBridge or SNS, buffer with SQS and a dead-letter
> queue, process with Lambda or ECS consumers, store idempotency keys in DynamoDB, and use
> CloudWatch and X-Ray for observability — with blue/green via CodeDeploy or native ECS."

---

## COMMON FOLLOW-UPS

- **"How did you guarantee no lost bookings?"** → The critical path (the booking itself) stayed
  synchronous and transactional; only non-critical work went async, with DLQs + persistence +
  idempotency so nothing is silently dropped.
- **"What about ordering/duplicates?"** → Idempotent consumers keyed on a booking/event ID;
  FIFO queues or dedupe where ordering matters.
- **"How did you handle a poison message?"** → DLQ + alerting; investigate out-of-band without
  blocking the main flow.
- **"Why not just scale the synchronous system?"** → Scaling doesn't fix coupling — one slow
  dependency still cascades. Decoupling addresses the root cause, not the symptom.

---

## 30-SECOND INTERVIEW VERSION

> "Our reservation platform relied heavily on synchronous service-to-service calls, which made
> it vulnerable to latency spikes and cascading failures. I led an architecture assessment and
> identified several non-critical operations that could be decoupled from the booking
> transaction. I introduced an event-driven design using asynchronous messaging, retry
> mechanisms, dead-letter handling, and blue/green deployment patterns. This improved
> resiliency, handled peak traffic more effectively, reduced customer-facing latency, and
> significantly lowered operational risk during releases."

---

## ONE-LINE TAKEAWAY

**Synchronous chain → one slow dependency cascades. Fix: split critical vs non-critical, keep
the critical path synchronous, push the rest to an event-driven async model (message bus + SQS
buffering) with reliability controls (retries, DLQ, idempotency) and blue/green for safe
releases. Result: resilient, spike-absorbing, lower-latency, lower-risk. On AWS: EventBridge/SNS
+ SQS + Lambda/ECS + DynamoDB idempotency + CloudWatch/X-Ray.**
