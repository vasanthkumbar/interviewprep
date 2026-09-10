# 15 — Challenges & Solutions (Landing Zone → Network → Architecture → Security)

> "What challenges did you face?" separates people who did the work from people who read about
> it. Answer each as: **specific problem → why it was hard → how you solved it.** Pick 2–3 per
> stage in the interview, not all. Frame as problems diagnosed and solved, not complaints.

---

## 1. LANDING ZONE CHALLENGES

**OU / account structure decisions**
- *Problem:* Get the OU/account boundaries wrong and it's painful to change later.
- *Why hard:* Had to decide isolation boundaries — PCI vs non-PCI, prod vs non-prod, shared
  services — up front.
- *Solution:* Drove structure off compliance and blast-radius requirements, not convenience.

**SCP guardrails breaking legitimate work**
- *Problem:* An overly strict SCP blocked legitimate actions; teams hit walls.
- *Why hard:* Balancing security vs not being a bottleneck.
- *Solution:* Iterated — start with detective controls, tighten to preventive once real access
  patterns were understood.

**Account vending scaling beyond my use case**
- *Problem:* Built vending for my needs; broke for teams with different CIDRs, AD groups, OU
  placement.
- *Why hard:* One-size config didn't fit diverse teams.
- *Solution:* Generalized it — integrated IPAM (no CIDR conflicts), added RAM-propagation and SSO
  group pre-checks, an intake form. Zero failed provisions after; 15 accounts self-served next
  quarter.

**Control Tower's console-first setup**
- *Problem:* CT enablement is console-driven, but we wanted everything as code.
- *Solution:* Layered Terraform / AFT on top for repeatability while CT owned the baseline.

---

## 2. NETWORK CHALLENGES

**Asymmetric routing with centralized inspection ★ (the classic one)**
- *Problem:* Stateful firewall saw the outbound packet but not the return, so it dropped it.
- *Why hard:* Silent — everything looks wired but traffic fails; easy to miss.
- *Solution:* Enabled **appliance mode** on the inspection VPC's TGW attachment + corrected the
  inspection-VPC route tables so return traffic goes back through the firewall. Verified with
  packet captures.

**IP address planning / CIDR overlaps**
- *Problem:* Overlapping CIDRs (esp. with on-prem) — TGW can't cleanly route between them.
- *Solution:* Used **IPAM** for disciplined allocation up front; retrofitting is painful.

**Hybrid DNS both directions**
- *Problem:* AWS resolving on-prem names and vice versa was fiddly (Route 53 Resolver inbound/
  outbound endpoints + forwarding rules).
- *Why hard:* Silent blocker — if wrong, apps can't find each other by name and nothing migrates.
- *Solution:* Inbound endpoint (on-prem→AWS), outbound endpoint + forwarding rules (AWS→on-prem).

**TGW route-table design for segmentation**
- *Problem:* Making PCI physically unroutable to non-PCI.
- *Solution:* Careful association/propagation design so segmentation is enforced at the network
  layer, not policy.

---

## 3. ARCHITECTURE CHALLENGES (3-tier + evolution)

**Diagnosing the real bottleneck (not guessing) ★**
- *Problem:* Timeouts under load; easy to guess wrong and optimize the wrong thing.
- *Solution:* Used **Dynatrace** to trace every hop → found two causes: non-critical work on the
  critical path + single Oracle primary saturated by reads. Diagnosis was the hard part.

**Deciding what could safely go async**
- *Problem:* Can't fire-and-forget a booking the customer's waiting on.
- *Solution:* Got the critical-vs-non-critical boundary right — booking commit stays synchronous;
  notifications/audit/analytics/partner updates go async.

**Making async reliable (no lost transactions)**
- *Problem:* Decoupling risks lost messages / double-processing.
- *Solution:* Idempotent consumers (dedupe on event ID via DynamoDB), DLQs, persistence, retries
  — the real engineering, not the queue itself.

**Oracle read-replica consistency**
- *Problem:* Replication lag → risk of stale reads.
- *Solution:* Routed read-after-write queries (e.g., confirming a just-made booking) to the
  primary; offloaded tolerant reads to replicas.

---

## 4. SECURITY CHALLENGES

**Security groups referencing each other at scale**
- *Problem:* SG-to-SG microsegmentation gets complex as services multiply.
- *Solution:* Discipline + good IaC; avoid accidental over-permissioning.

**PCI segregation — pushback from teams ★ (people challenge)**
- *Problem:* App team wanted PCI + non-PCI co-mingled for simplicity.
- *Why hard:* Non-technical — needed to influence, not mandate.
- *Solution:* Made it a business decision with a one-page 3-year cost comparison showing
  co-mingling drags everything into PCI scope, ~doubling audit cost. Took it to the compliance
  architect. Separation won on the numbers; passed the audit first time.

**PII in logs (compliance gap)**
- *Problem:* PII masking often applies to responses, but original content can still hit
  CloudWatch logs in plain text.
- *Solution:* Encrypt logs with KMS, restrict access, set retention.

**Least privilege without breaking things**
- *Problem:* Truly least-privilege IAM without breaking the app.
- *Solution:* Start tighter, watch what breaks via CloudTrail, adjust. Too tight blocks the app;
  too loose fails the audit.

---

## CROSS-CUTTING (the "meta" challenges — sound senior)

**Sequencing / dependencies**
> "Strict ordering — network needs the landing zone, the app needs the network. Managing those
> dependencies so teams weren't blocked was a coordination challenge as much as technical."

**Not being the bottleneck**
> "Everything routed through me early. I made it self-service — account vending, reusable
> patterns — so it scaled without me in every decision."

**Balancing security with delivery speed**
> "Guardrails and segmentation add friction, but the deadline was fixed. Guardrails not gates —
> secure without slowing teams."

---

## TOP 3 TO LEAD WITH (best diagnosis→solution arcs)

1. **Asymmetric routing** (network) — specific, shows deep hands-on knowledge.
2. **Diagnosing the bottleneck with Dynatrace** (architecture) — shows you measure, not guess.
3. **PCI segregation cost argument** (security) — shows you influence with data, not just tech.

---

## THE CRISP "WHAT WERE THE CHALLENGES?" ANSWER

> "A few stand out. In the landing zone, balancing SCP guardrails so they secured without blocking
> legitimate work — I iterated from detective to preventive. In networking, the classic
> asymmetric-routing trap with centralized inspection — the firewall saw the outbound packet but
> not the return and dropped it; I fixed it with appliance mode and corrected route tables,
> verified with packet captures. In the architecture, the hard part was diagnosing the real
> bottleneck rather than guessing — Dynatrace showed it was non-critical work on the critical path
> plus a saturated Oracle primary. And in security, the PCI segregation was as much a people
> challenge as technical — the app team wanted to co-mingle for simplicity, and I won the
> separation with a cost argument showing it doubles audit scope. The common thread: diagnose with
> evidence, then solve at the root."

---

## ONE-LINE TAKEAWAY

**Challenges by stage — Landing zone: SCP guardrails vs bottleneck (detective→preventive), account
vending generalization (IPAM). Network: asymmetric routing (appliance mode), CIDR overlaps (IPAM),
hybrid DNS both ways. Architecture: diagnosing the real bottleneck (Dynatrace), critical-vs-non-
critical boundary, reliable async (idempotency/DLQ), read-replica consistency. Security: SG-chain
at scale, PCI segregation won on cost data, PII-in-logs (KMS), least privilege via CloudTrail
iteration. Meta: dependency sequencing, not being the bottleneck, guardrails-not-gates. Diagnose
with evidence, solve at the root.**
