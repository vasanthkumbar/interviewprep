# Presidio - AWS Solutions Architect Interview Prep (45 min, Golden Jacket)

## The Role (Different from Mastercard)
```
Presidio Professional Services - AWS Solutions Architect
├── Consulting + pre-sales (20%) + hands-on delivery (80%)
├── Client-facing trusted advisor
├── Full lifecycle: discovery → design → implement → optimize
├── Migration, modernization, cloud-native, landing zones
└── They STRESS: migration process (discovery → 6 Rs → landing zone → delivery)

Interviewer: AWS Golden Jacket (12+ certs), friendly, chatty.
= conversational, wants real depth + someone clients will like.
```

## My Positioning (ProServe-aligned)
```
"I've delivered ProServe-style AWS engagements end-to-end: discovery and
assessment, landing zone build, migration execution, and optimization. I know
the methodology - CAF for adoption strategy, assess-mobilize-migrate framework,
Well-Architected reviews, the 6 Rs. I've run discovery workshops, shaped
solutions, and delivered hands-on. I bring AWS-native delivery standards."
```

---

## PART 1: The 6 Rs (Know Cold - They Stress This)

```
1. REHOST (lift-and-shift): move as-is, no changes. Tool: MGN. Fast, low risk.
2. REPLATFORM (lift-tinker-shift): minor optimization (MySQL→RDS). Managed benefits.
3. REPURCHASE (drop-and-shop): move to SaaS (on-prem CRM→Salesforce).
4. REFACTOR/RE-ARCHITECT: rewrite cloud-native (monolith→microservices). Most effort/benefit.
5. RETIRE: turn off unused apps (discovery finds 10-20%). Instant savings.
6. RETAIN (revisit): keep on-prem (compliance, latency, not ready). Migrate later.
(7. RELOCATE: VMware→VMware Cloud on AWS, no conversion.)

WORKED EXAMPLE (per app decision):
├── Old file server nobody uses → RETIRE
├── Commodity web app → REHOST (MGN, quick)
├── MySQL on EC2 → REPLATFORM (to RDS, managed)
├── On-prem Exchange → REPURCHASE (to O365)
├── Core monolith needing scale → REFACTOR (microservices on EKS)
├── Mainframe with no path yet → RETAIN (hybrid via DX)
└── "I assess each app, assign an R based on business value, risk, effort, and cost."
```

---

## PART 2: Migration Journey (Discovery → Delivery)

```
ASSESS:
├── Discovery: Application Discovery Service, Migration Evaluator (what exists, dependencies)
├── Portfolio analysis, TCO, migration readiness (MRA)
├── CAF assessment (6 perspectives: Business, People, Governance, Platform, Security, Ops)
├── Business case + 6 Rs decision per app
└── Output: roadmap, wave plan

MOBILIZE:
├── Landing zone (Control Tower/LZA, multi-account, SCPs, IAM Identity Center)
├── Networking (TGW, centralized egress/inspection, DX to on-prem)
├── Security baseline (guardrails, GuardDuty, Config, Security Hub)
├── IaC (Terraform), CI/CD, migration tooling (MGN, DMS)
├── Pilot migration (prove process on low-risk apps)
└── Output: foundation ready, process proven

MIGRATE & MODERNIZE:
├── Wave planning (group apps by dependency)
├── Execute per R strategy
├── Data migration (DMS full load + CDC)
├── Test, validate, cutover (rehearse first)
├── Optimize (right-size, Savings Plans, cost)
├── Decommission on-prem
└── Output: apps in cloud, optimized

FLOW: Discovery → Assess (6 Rs) → Mobilize (landing zone) → Migrate (waves) → Optimize → Decommission
```

---

## PART 3: Frameworks to Name-Drop (ProServe Language)

```
CAF (Cloud Adoption Framework): 6 perspectives. Readiness assessment, adoption strategy.
MAP (Migration Acceleration Program): AWS-funded, assess→mobilize→migrate.
Well-Architected Framework: 6 pillars (OpEx, Security, Reliability, Performance, Cost, Sustainability).
Well-Architected Reviews (WAR): core ProServe activity - assess against pillars.
AWS Prescriptive Guidance: documented patterns/playbooks.
Migration Hub: tracking migration progress.

TOOLS:
├── Discovery: Application Discovery Service, Migration Evaluator
├── Migration: MGN (Application Migration Service), DMS, SCT (Schema Conversion Tool)
├── Landing zone: Control Tower, Landing Zone Accelerator, Terraform
└── Well-Architected Tool
```

---

## PART 4: My Migration War Stories (Consultancy-Framed)

### Story 1: Oracle → Aurora PostgreSQL (REPLATFORM)
```
ASSESS: SCT assessment (85% auto-convertible, 15% manual), TCO (Oracle licensing = huge cost),
        strategy = replatform, business case = eliminate licensing + managed service.
MOBILIZE: DMS setup, SCT schema conversion, pilot on non-critical DB first.
MIGRATE: SCT converts schema (PL/SQL→PL/pgSQL), DMS full load (2TB, 6hrs) + CDC (<5s lag),
        2-week parallel run, hourly validation (row counts + checksums),
        30-min cutover window (stop writes → CDC catches up → validate → switch → start apps),
        DMS reverse replication ready as rollback.
OUTCOME: 60% cost reduction ($200K→$80K/year), Oracle license eliminated, Aurora Multi-AZ HA.
HARDEST: stored procedures - CONNECT BY→WITH RECURSIVE, cursors, packages. 12 procs = 2 weeks.
```

### Story 2: HP NonStop → Cloud (REFACTOR, partner-assisted)
```
"Partner converted COBOL/TAL → Java microservices. I owned everything else:
target architecture (EKS, Aurora, MQ/SQS), database migration (custom ETL - NonStop
has no DMS support), platform prep (EKS, CI/CD, monitoring), cutover coordination
(parallel run, gradual traffic shift 10%→50%→100%, fallback ready)."
ONE-LINER: "Partner built the car. I built the road, garage, and fuel station."
```

### Story 3: Greenfield Landing Zone (300+ accounts)
```
ASSESS: CAF across 6 perspectives, compliance (PCI), team topology, account strategy.
MOBILIZE: Control Tower, multi-account (mgmt, log archive, audit, security, shared, network,
        workloads), OU structure, SCPs (region restrict, deny public S3, enforce encryption),
        IAM Identity Center (SSO), TGW hub-spoke, centralized egress+inspection, DX,
        org-wide CloudTrail/Config/GuardDuty/Security Hub, Terraform account vending.
OUTCOME: 300+ accounts governed, self-service vending (compliant accounts in hours),
        structural security (SCPs), 50% faster provisioning.
```

---

## PART 5: Technical Quick-Refs (Be Ready to Discuss)

### Terraform vs CloudFormation
```
Terraform: multi-cloud, huge module ecosystem, state management (S3+DynamoDB lock),
           HCL, plan/apply. Use: multi-cloud, existing TF skills, community modules.
CloudFormation: AWS-native, no state to manage (AWS tracks), integrates with StackSets,
                drift detection built-in. Use: pure AWS, want AWS-managed state.
ProServe reality: both. Terraform more common for portability. CFN for AWS-native/StackSets.
```

### ECS vs EKS vs Lambda vs Fargate
```
Lambda: event-driven, short tasks, no servers. Cold starts. Pay per invocation.
Fargate: containers, no cluster management, simple. Serverless containers.
ECS: AWS-native container orchestration, simpler than EKS, tight AWS integration.
EKS: Kubernetes, portable, huge ecosystem, complex. Multi-service, team knows K8s.
Rule: event-driven→Lambda. Simple containers→Fargate. AWS-native orchestration→ECS.
      Kubernetes/portability→EKS.
```

### Well-Architected 6 Pillars
```
1. Operational Excellence (run + monitor + improve)
2. Security (protect data, systems, assets)
3. Reliability (recover from failure, scale)
4. Performance Efficiency (right resources, evolve)
5. Cost Optimization (avoid unnecessary cost)
6. Sustainability (minimize environmental impact)
```

### TCP vs UDP (previously flagged - know cold)
```
TCP: connection-oriented (3-way handshake), reliable, ordered, retransmission.
     HTTP, databases, SSH. Reliability over speed.
UDP: connectionless, fast, no guarantees. DNS, video, VoIP, gaming. Speed over reliability.
```

---

## PART 6: The Conversation Flow (45 min, chatty)

```
1. Rapport + intro (5 min): 15 yrs, ProServe delivery, migrations, landing zones
2. "Tell me about a migration you led" (10-15 min): Oracle→Aurora full lifecycle
   → he'll drill: cutover? data validation? rollback? (be ready)
3. "How would you approach a client migration?" (10 min): discovery→CAF→6Rs→landing zone→waves
4. Technical depth (10 min): Terraform vs CFN, ECS/EKS, landing zone security, TCP/UDP
5. Consulting/soft (5 min): difficult client, explain to non-technical (community teaching)
6. Your questions (5 min)
```

---

## PART 7: Questions to Ask Him
```
├── "What does your typical engagement look like - project length, team size?"
├── "What's the mix of migration vs cloud-native vs modernization work?"
├── "How does Presidio balance the pre-sales and delivery for architects?"
├── "What industries are your main clients in?"
├── "Post-TransACT acquisition, how's the AWS practice growing?"
├── "What does success look like in the first 6 months?"
└── (To Golden Jacket) "What's kept you at the AWS depth you're at - what do you enjoy?"
```

---

## HONESTY GUARDRAIL
```
DO: describe real work (Oracle→Aurora, landing zones, HP NonStop) in ProServe terms.
DO: use methodology language you understand (CAF, 6 Rs, WAR, assess-mobilize-migrate).
DON'T: claim AWS employment if you weren't AWS-badged (checkable, fatal).
DON'T: invent specific clients or fabricate certs.
IF PUSHED on specifics you don't recall: "That was a while back, but the approach was..."
     → pivot to methodology you genuinely know.
```
