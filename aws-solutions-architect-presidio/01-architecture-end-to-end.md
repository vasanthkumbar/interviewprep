# 01 — Architecture End-to-End (ProServe-Framed)

> Source: `interview-answers/round-1/01-architecture-end-to-end.md`
> Same real story (greenfield landing zone + first critical-app migration on a 12-month
> deadline). Re-dressed in AWS Professional Services / consultancy language:
> methodology name-drops, structured delivery, client-friendly humor, WAR + security
> review + pre-sales angles. Nothing invented — just repositioned.

**Answers:** "Tell me about architecture you designed end-to-end" / "Complex project you
led" / "Cloud migration experience" / "Greenfield AWS build" / "What are you most proud of?"

---

## THE PROSERVE LENS (what changes vs the round-1 version)

```
round-1 phrasing            →   ProServe phrasing
─────────────────────────────────────────────────────────────
"we had nothing on AWS"     →   "greenfield engagement, discovery-first"
"I wrote the TAD"           →   "assessment + TAD, framed against the CAF"
"decided per app"           →   "portfolio assessed against the 6 Rs"
"built the foundation"      →   "mobilize phase: landing zone"
"cutover"                   →   "rehearsed cutover with runbook + exit criteria"
"it worked"                 →   "met the success criteria we agreed up front"
"the app team"              →   "the client's app team" (frame yourself as advisor)
```

Lead with **assess → mobilize → migrate**. Drop CAF, 6 Rs, landing zone, Well-Architected,
Prescriptive Guidance, wave planning, runbook naturally — 2-3 per section, not a firehose.

---

## QUICK RECAP (glance before interview)

```
├── Greenfield AWS landing zone + first critical-app migration, hard 12-month deadline
├── Driven by a real business case: Oracle/VMware/DC/hardware renewals all due = migrate
├── Ran it as assess → mobilize → migrate (ProServe / MAP-style)
├── 4 workstreams I led: infra, networking, database, DevOps
├── Landing zone: Control Tower, OUs by PCI scope, SCP guardrails, Terraform vending
├── Networking: TGW hub-spoke, centralized inspection + egress, DX, hybrid DNS
├── Delivered: on time, PCI passed first audit, 99.99% uptime, became enterprise standard
└── Theme: repeatable landing zone + pragmatic judgment under a fixed deadline
```

---

## 90-SECOND CONSULTANCY OPEN (use this to start)

> "The one I lead with: the client had a hard 12-month deadline — Oracle, VMware,
> data-centre and hardware renewals all landing together, multi-million. Leadership made
> the call: don't renew, migrate to AWS. So this became a time-boxed migration with a real
> business case behind it — every month on-prem was burning licensing money.
>
> I ran it the way I'd run any Professional Services engagement: **assess, mobilize,
> migrate.**
>
> **Assess** — a two-week discovery workshop: application dependency mapping, infrastructure
> inventory, data flows, firewall rules, DNS. I framed the portfolio against the **6 Rs**;
> the core revenue app came out as a replatform. Captured it in a TAD and a business case
> tied to the renewal deadline, and reviewed it against the **Well-Architected** pillars.
>
> **Mobilize** — I built the **landing zone** first: Control Tower, an OU structure driven
> by PCI scope, SCP guardrails, and Terraform account vending so other programme teams
> weren't queued behind me. Hub-and-spoke on **Transit Gateway**, centralized inspection and
> egress, dual **Direct Connect**, hybrid DNS. Security baseline — GuardDuty, Config,
> Security Hub, CloudTrail — org-wide from day one.
>
> **Migrate** — EKS platform, CI/CD, database replication and observability all stood up
> *before* the app moved. Then a rehearsed, wave-based cutover.
>
> Delivered on time, PCI passed first audit, 99.99% uptime — and it became the enterprise
> standard landing zone other teams vended into."

Then stop. Let him steer to the part he wants.

---

## 5-MINUTE ANSWER (structured, ProServe-flavored)

> "Architecture I'm most proud of — I led a greenfield AWS landing-zone build and the first
> critical-application migration onto it. Greenfield to production on a fixed clock.
>
> **Context and business case.** Leadership change, and a stack of renewals due inside 12
> months — multi-million in Oracle, VMware, data-centre and hardware. The decision was to
> exit rather than renew. That gave me the thing every good engagement needs: a business
> case with a deadline. If we didn't deliver, the business had no platform to run on.
>
> **Assess.** I opened with discovery — two weeks mapping application dependencies, data
> flows, and the on-prem estate: servers, databases, middleware, network paths, firewall
> rules, DNS. I framed the portfolio against the **6 Rs** and built the target-state TAD.
> You can't design a target state without understanding the source properly — I used team
> interviews, existing network diagrams, and actual traffic analysis to build the dependency
> map. This is basically archaeology with better coffee — every client swears the docs are
> complete right up until you find the server under someone's desk running payroll.
>
> **Mobilize — the landing zone.** Organizations with Control Tower, implemented in
> Terraform. OU structure driven by two things: compliance and operational isolation. We're
> PCI in-scope, so hard boundaries between PCI and non-PCI. Security OU with log archive and
> tooling, Infrastructure OU with the network hub and shared services, then PCI, Workloads-
> Prod, Workloads-Non-Prod, Sandbox. **SCP guardrails** per OU: deny outside the approved
> region, deny public S3, enforce encryption at creation, protect CloudTrail and Config from
> being disabled. Even an account admin can't override an SCP — that's the hardest guardrail.
>
> Then a Terraform **account vending** machine — a team requests an account and gets it
> fully baselined in about 30 minutes: VPC, TGW attachment, IAM roles, Config, CloudTrail to
> central log archive. That mattered because other programme teams were queued behind me for
> cloud access, and I couldn't be the bottleneck.
>
> **Mobilize — networking.** The most complex piece. Hub-and-spoke from a central network
> account: **Transit Gateway** as the hub, shared via RAM; VPCs created centrally and shared
> to workload accounts so teams get subnets but I keep control of routing and IP allocation.
> IPAM for addresses. The critical design was the TGW route tables — PCI, Non-PCI, Shared
> Services, Egress — where the PCI table only routes to shared services and egress and is
> physically unroutable to non-PCI. Enforcement at the network layer, not a policy someone
> can forget. Centralized inspection north-south and, for PCI, east-west too — with a
> deliberate trade-off to *not* inspect non-PCI-to-non-PCI internal traffic. Inspect what
> matters, don't over-engineer what doesn't. Dual **Direct Connect** with a DX Gateway on
> TGW, and Route 53 Resolver for hybrid DNS both directions — the piece that ties everything
> together and blocks the whole migration if you miss it.
>
> **Migrate — platform and app.** The client's app team chose to refactor into microservices,
> so my job was the platform they'd land on: EKS across three AZs, IRSA, namespace quotas,
> the Load Balancer Controller, External Secrets. CI/CD on Jenkins with a shared library so
> every team inherits the same build/scan/deploy stages and security gates. Database: Oracle
> on EC2 with Data Guard, KMS-encrypted, GoldenGate replication from on-prem — initial load
> then continuous CDC, with validation criteria defined up front: hourly row counts, daily
> checksums, lag alarmed in CloudWatch. And I stood up observability *before* the app moved,
> not after — CloudWatch, Dynatrace APM, centralized logs, PagerDuty with a runbook linked to
> every alert — and baselined on-prem metrics so we could prove AWS performed as well or
> better.
>
> By around month six we had a governed landing zone, end-to-end networking including DX and
> hybrid DNS, the EKS platform, CI/CD, database replicating, and monitoring live. Foundation
> complete, then we deployed services and tested against the success criteria we'd agreed.
>
> **Outcome.** Delivered inside the 12 months, PCI passed first audit — the auditor
> specifically called out the clean segmentation — 99.99% uptime, and the landing zone became
> the enterprise standard other teams vended into. Repeatable, governed, and it scaled without
> me in the room."

---

## THREE-DECISION SPINE (the "what made it hard" the interviewer loves)

Frame these as consultancy judgment calls, not just war wounds.

```
1. PCI segregation — advisory + business case
   The client's app team wanted PCI and non-PCI co-mingled (simpler, fewer hops).
   I pushed back with a one-page 3-year cost comparison: co-mingling drags every
   component into PCI scope, roughly doubling audit cost. Took it to the compliance
   architect. Separation won on the numbers, not on my opinion. Passed PCI first time.
   → ProServe move: "I made it a business decision with data, not a technical preference."

2. RDS → Oracle-on-EC2 pivot — pragmatism under a fixed deadline
   Target was RDS for Oracle; three weeks of testing surfaced blockers (hierarchical
   query plans, Advanced Queuing limits, hard-coded TNS/wallet paths). I gave the sponsor
   three options with data — push through (risky), delay 6 months (deadline said no),
   or Oracle-on-EC2 BYOL as a safe interim with a documented Phase-2 path to Aurora.
   We took the pragmatic path. → "Perfect is the enemy of delivered."

3. Cutover abort at 2AM — judgment under pressure
   Two weeks of clean validation, then at cutover the GoldenGate lag climbed instead of
   draining — month-end batch had queued ~6 hours of changes and the 1Gbps DX was
   saturated. Fifteen people wanting to wait it out. I did the math, the lag was growing
   faster than real time, and I called the abort inside the rollback window. Added a
   dedicated DX VIF, cleared the batch runway, second attempt drained in 4 minutes, zero
   data loss. → "Rehearse cutover under realistic volumes, including the ugly month-end peak."
```

---

## DEPTH-ON-DEMAND (he WILL probe — your real answers, condensed)

```
"How did you enforce PCI separation?"
→ TGW route-table design: PCI table routes only to shared services + egress, physically
  unroutable to non-PCI. Plus east-west inspection on PCI traffic; deliberately not on
  non-PCI internal traffic (cost/latency trade-off).

"You mentioned centralized inspection — any gotchas?"
→ Asymmetric routing. Stateful firewall saw the outbound packet but not the return, so it
  dropped it. Fix: appliance mode on the inspection VPC's TGW attachment + corrected the
  inspection-VPC route tables so return traffic goes back through the firewall. Verified
  with packet captures. "Classic centralized-inspection gotcha — in the docs, easy to miss."

"Account vending broke other teams?"
→ Built for my use case; other teams had different AD groups, CIDR needs, OU placement.
  Integrated IPAM (no CIDR conflicts), added a RAM-propagation check before TGW attach,
  an SSO group pre-check, and an intake form. Zero failed provisions after; 15 accounts
  self-served the next quarter. "The platform had to scale without me as the bottleneck."

"Why EKS over ECS?"
→ App team already ran Kubernetes and wanted portability + the ecosystem. If they'd been
  AWS-native with no K8s skills, ECS/Fargate would've been the lighter-ops choice.

"How did you validate the DB migration?"
→ Hourly row counts, daily checksums, CDC lag alarmed in CloudWatch (>30s), 2-week parallel
  run before cutover. Exit criteria agreed up front, not improvised on the night.
```

---

## NAME-DROP CHECKLIST FOR THIS STORY

```
CAF (discovery/assess)  ·  6 Rs (portfolio decision)  ·  MAP-style assess/mobilize/migrate
Landing zone / Control Tower / LZA  ·  SCP guardrails  ·  Account vending
Transit Gateway / centralized inspection & egress / Direct Connect / hybrid DNS
Well-Architected (design bar) + Prescriptive Guidance (inspection pattern)
Wave planning  ·  cutover rehearsal / runbook  ·  success & exit criteria  ·  TCO / business case
```

---

## CLIENT-FRIENDLY HUMOR (land 1, only if he's warm)

```
├── Discovery: "Discovery is basically archaeology with better coffee — every client has
│      documentation right up until you find the server under someone's desk running payroll."
├── Landing zone: "A good landing zone is like plumbing — nobody notices it until it's wrong,
│      and then suddenly everyone's an expert."
└── Cutover: "The cutover always looks perfect in the runbook. Then month-end batch shows up
       at 2AM like an uninvited guest."
```

---

## 3-MINUTE VERSION (if he wants it tight)

> "Greenfield AWS landing zone plus the first critical-app migration, on a hard 12-month
> deadline driven by renewals — Oracle, VMware, data centre. I ran it assess → mobilize →
> migrate. Assess: discovery workshop, dependency mapping, portfolio against the 6 Rs, TAD
> and business case. Mobilize: Control Tower landing zone, PCI-driven OUs, SCP guardrails,
> Terraform account vending, TGW hub-spoke with centralized inspection and egress, Direct
> Connect and hybrid DNS, security baseline org-wide. Migrate: EKS, CI/CD, GoldenGate CDC
> for the database, observability first, then a rehearsed cutover.
>
> Three judgment calls made it real: I held the PCI separation with a cost-based business
> case and passed the audit first time; I pivoted from RDS to Oracle-on-EC2 when testing
> surfaced blockers, with a documented Phase-2 to Aurora; and I aborted the first cutover at
> 2AM when replication lag climbed, fixed the bandwidth, and delivered a clean cutover with
> zero data loss. On time, PCI passed, 99.99% uptime, and it became the enterprise standard
> landing zone."

---

## FOLLOW-UPS

```
"What would you do differently?" → Rehearse cutover with production-volume data including
   the month-end batch peak — that's exactly what bit us.
"How did you manage timeline risk?" → Weekly RAG to the sponsor; escalated same day when the
   cutover failed rather than hiding it.
"Why not delay?" → The renewal deadline was fixed — the business case didn't allow it.
"Team structure?" → 3 engineers + a DBA. I designed and reviewed the critical PRs; they built.
```
