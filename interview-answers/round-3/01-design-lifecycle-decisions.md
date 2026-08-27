# Round 3: Design Process, Lifecycle & Decision-Making

## PART 1: Questions I Ask Before Designing

I never design in a vacuum. Requirements drive every decision.

### Business Context
```
"What problem are we solving?" (WHY, not what to build)
"Who uses it? How many?" → 500 staff vs 50M cardholders = totally different architecture
"What's the timeline?" → 6-week MVP (managed/serverless) vs 12-month (proper microservices)
"Revenue/criticality?" → internal tool vs payment system
"What if it goes down?" → annoyance vs $1M/hour lost
```

### Scale & Performance
```
"Traffic pattern?" → steady vs 10x Black Friday spike (auto-scaling, pre-scale)
"How fast must data update?" → real-time (sync, strong consistency) vs minutes (async, eventual)
"Global or regional?" → data residency (GDPR), latency routing, multi-region
```

### Reliability
```
"Availability target?" → 99.9% (single region multi-AZ) vs 99.99% (multi-region, 2x cost)
"What if down 1 hour?" → tolerance defines DR tier
"RPO/RTO?" → drives replication strategy (sync vs async, warm vs hot standby)
```

### Compliance & Security
```
"What data?" → PII (GDPR), PCI, classification drives controls
"PCI scope?" → storing cards? (huge) or tokenized? (minimized)
"Who accesses data?" → row-level security, IAM scoping, break-glass
```

### Integration
```
"What does it connect to?" → on-prem (hybrid/DX), other services (API/events/batch)
"How does data arrive?" → real-time stream (Kafka/Kinesis) vs nightly batch (S3)
```

### Team & Operations
```
"Who builds/operates it?" → match tech to team skills (don't force unfamiliar tech)
"Deployment frequency?" → weekly (canary, feature flags, rolling)
```

### Key Point
> "500 users vs 50 million is a completely different architecture. 99.9% vs 99.99% doubles cost. Real-time vs eventual changes sync vs async. I design to REQUIREMENTS, not my favourite technology. Architecture is the OUTPUT of good questions."

---

## PART 2: Full Lifecycle (Idea to Production)

```
PHASE 1: DISCOVERY & REQUIREMENTS (wk 1-2)
├── Gather requirements, stakeholder interviews, scope, constraints, budget
└── Gate: business confirms

PHASE 2: HIGH-LEVEL DESIGN (wk 2-4)
├── TAD/HLD: architecture, tech choices + rationale, trade-offs, cost, risks, alternatives
└── Multiple options with recommendation

PHASE 3: REVIEWS & SIGN-OFFS (wk 4-6)
├── Peer review → Security (threat model, InfoSec) → Data/Privacy (GDPR, DPIA)
├── Platform/infra review → Cost (FinOps) → ARB (final architecture approval)
└── Gate: all sign-offs collected

PHASE 4: DETAILED DESIGN (wk 6-8)
├── LLD: API contracts, data models, network design, IAM, IaC plan, CI/CD, test strategy
└── Teams have enough to build

PHASE 5: BUILD (wk 8-20, iterative)
├── Infra via Terraform/CDK (peer-reviewed PRs, no manual clicks)
├── Apps built in sprints
├── PPA: oversight, unblock, review key PRs, ensure standards
└── dev → staging via same IaC

PHASE 6: TESTING (wk 18-22)
├── Functional → integration → load/performance → security (pen test) → DR → UAT
└── Gate: all pass + business sign-off

PHASE 7: PRE-PROD / CHANGE APPROVAL (wk 22)
├── CAB approves prod deploy, runbooks ready, monitoring configured, rollback validated
└── Gate: go/no-go

PHASE 8: PRODUCTION DEPLOYMENT
├── Canary (5% → monitor → expand → 100%) or blue-green
├── Feature flags, war room, validate canaries/error rates
└── Gate: production stable

PHASE 9: HYPERCARE (wk 1-4 post-launch)
├── Heightened monitoring, fast response, tune scaling/cost
└── Transition to steady-state ops

PHASE 10: STEADY STATE + CONTINUOUS IMPROVEMENT
├── Handover to ops/SRE, PIR (post-implementation review), iterate, evolve
```

### PPA Role Throughout
```
├── Phases 1-4: LEAD (requirements, design, reviews, sign-offs)
├── Phase 5: OVERSEE (unblock, review, standards - not hands-on coding)
├── Phase 6-7: VALIDATE (design met? tests confirm? risks addressed?)
├── Phase 8-9: SUPPORT (go/no-go, available during launch)
├── Phase 10: REVIEW (PIR, lessons, evolve)
└── Own architecture end-to-end. Teams execute. You govern + guide.
```

### Gates (nothing proceeds without passing)
```
Requirements → business sign-off
Design → ARB + Security + Data + Cost
Build → code review + standards
Test → QA + UAT + Security + DR
Deploy → CAB
Live → go/no-go
That's enterprise governance. No skipping.
```

### One-Liner
> "Requirements → TAD → reviews (security, data, cost, ARB) → detailed design → build via IaC and CI/CD → testing → CAB → canary deployment → hypercare → steady state with PIR. I lead design and reviews, oversee build, validate against design, own the architecture end-to-end. Each phase has a gate - nothing proceeds without sign-off."

---

## PART 3: How I Choose Between Options

### Framework: Weighted Trade-Off Analysis

```
STEP 1: DEFINE CRITERIA (from requirements)
├── Cost, time-to-market, scalability, reliability, security/compliance,
│   operational complexity, team familiarity, vendor lock-in, maintainability
└── Not all equal - some matter more for THIS problem

STEP 2: WEIGHT (what matters MOST here?)
├── Payment system: reliability + security highest
├── Startup MVP: time-to-market + cost highest
├── Internal tool: operational simplicity highest
└── Same options score differently based on weighting

STEP 3: SCORE each option honestly (strengths AND weaknesses)

STEP 4: RECOMMEND with reasoning + the trade-off accepted
```

### Example: EKS vs Lambda vs Fargate
```
Criteria (weighted): team knows containers (HIGH), sustained traffic (HIGH), cost (MED)

                 EKS       Lambda        Fargate
Team familiar    High      Low           High
Sustained        Good      Cold start    Good
Cost at scale    Good      Expensive     Medium
Ops overhead     Cluster   None          Low

DECISION: EKS
WHY: "Team knows containers. Traffic sustained (Lambda cold starts hurt critical path).
Multiple services = bin-packing justifies cluster overhead. If ONE simple service → Fargate."
```

### Key Principles
```
1. REVERSIBLE vs IRREVERSIBLE (one-way vs two-way doors):
├── Reversible (easy to change): decide fast, move on
├── Irreversible (SQL vs NoSQL for core data): deliberate carefully
└── Match rigour to reversibility

2. PROVE WITH DATA: unsure? PoC. Test both. Measure. (MonetDB vs Exadata: data decided)

3. INVOLVE STAKEHOLDERS: present options, they know constraints, buy-in. But I make final call.

4. DOCUMENT (ADR): what chosen, considered, WHY, trade-off accepted

5. NO PERFECT OPTION: best = best FIT for context, not best in absolute. Honest about trade-off.
```

### One-Liner
> "Weighted trade-off analysis. Define criteria from requirements, weight by what matters most for THIS problem, score each option honestly. No option is perfect - every choice is a trade-off. Reversible decisions I move fast; irreversible ones I'm deliberate, sometimes prototyping to prove with data. Present options to stakeholders, make the call, document as an ADR. Best = best FIT for context, not best in absolute."

---

## Addresses Round 2 Concern (Enterprise Process)

> "This lifecycle IS how I work in large enterprises. I don't bypass process - I lead through it. Requirements, TAD, reviews, ARB, CAB, gated deployment. Process at scale is governance, not bureaucracy. And I make it efficient: self-service platforms, automated approvals for low-risk, golden paths so teams don't wait on me."
