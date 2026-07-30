# Cost Management - Scenario-Based Interview Questions

---

## Scenario 1: Bill Doubled Overnight

### Question

> "You come in Monday morning and AWS bill alerts show last month's spend was $180K - double the usual $90K. The CEO is asking what happened. How do you investigate and prevent recurrence?"

### Answer

**Investigation workflow (in order):**

```
Step 1: Cost Explorer - which SERVICE spiked?
  aws ce get-cost-and-usage --time-period Start=2026-06-01,End=2026-07-01 \
    --granularity DAILY --metrics UnblendedCost --group-by Type=DIMENSION,Key=SERVICE
  → Find: EC2 jumped from $40K to $110K

Step 2: Which ACCOUNT caused it?
  --group-by Type=DIMENSION,Key=LINKED_ACCOUNT
  → Find: Account "analytics-dev" went from $5K to $75K

Step 3: Which RESOURCE?
  CUR query in Athena:
  SELECT resource_id, SUM(cost) FROM cur WHERE account_id = 'analytics-dev'
    AND month = '6' GROUP BY resource_id ORDER BY SUM(cost) DESC
  → Find: 50 x p3.8xlarge instances running 24/7 for 3 weeks

Step 4: WHO launched them?
  CloudTrail: filter eventName=RunInstances, account=analytics-dev
  → Find: ML engineer launched for training, forgot to terminate

Step 5: ROOT CAUSE
  → No budget alarm on this account (oversight)
  → No SCP blocking GPU instances in dev
  → No auto-termination policy
```

**Prevention (structural):**

```
Immediate:
├── Terminate the instances (save $2.5K/day)
├── Set budget alarm on analytics-dev: $10K/month
└── Alert fired retrospectively would have caught at $8K

Structural (prevent recurrence):
├── SCP on Non-Prod OU: deny p3/p4/p5 instance types
├── Budget auto-action: SNS → Lambda → stop instances at 150% budget
├── Tag enforcement: deny RunInstances without "TerminateBy" tag
├── Lambda: nightly scan for instances older than 7 days in dev → notify + auto-stop
└── Cost Anomaly Detection: would have alerted within hours, not weeks
```

| Evaluates | Demonstrates |
|-----------|-------------|
| Investigation methodology | Systematic: service → account → resource → who → why |
| Prevention mindset | Structural controls, not just "tell people to be careful" |
| Tooling knowledge | Cost Explorer, CUR/Athena, CloudTrail correlation |

---

## Scenario 2: Chargeback Model for 50 Teams

### Question

> "Finance wants to implement chargeback - each of 50 application teams pays for their own AWS usage from their budget. But you have shared infrastructure (Transit Gateway, logging, security tooling, CI/CD) that costs $40K/month. How do you design the attribution model?"

### Answer

**Three-tier attribution:**

```
Tier 1: Direct costs (easy - 80% of total spend)
├── Account-per-app in production → bill IS the app cost
├── EC2, RDS, Lambda in team's account → 100% attributed to team
└── No ambiguity. AWS bill splits naturally by account.

Tier 2: Shared infrastructure (needs allocation - 15% of spend)
├── Transit Gateway ($3K/month)
│   └── Allocate by: data transfer per account (CUR shows per-attachment usage)
├── Centralized logging ($5K/month)
│   └── Allocate by: log volume ingested per account (CloudWatch metrics)
├── Security tooling ($8K/month - GuardDuty, SecurityHub, Config)
│   └── Allocate by: even split across all accounts (everyone benefits equally)
├── Direct Connect ($10K/month)
│   └── Allocate by: data transferred per account over DX
├── CI/CD shared services ($4K/month)
│   └── Allocate by: pipeline execution count per team
└── Network Firewall ($10K/month)
    └── Allocate by: traffic inspected per account

Tier 3: Platform team overhead (fixed - 5% of spend)
├── Platform team tooling, management account costs
└── Allocate by: flat percentage of each team's direct spend (e.g., 5% surcharge)
```

**Implementation pipeline:**

```
CUR 2.0 (line-item data)
    ↓
S3 bucket (raw data)
    ↓
Glue ETL job (weekly):
├── Tag enrichment (join with team/app metadata)
├── Shared cost calculation (proportional splits per rules above)
├── Aggregation by team, environment, service
    ↓
Athena (queryable)
    ↓
QuickSight dashboard:
├── Per-team: "Your total cost this month: $X direct + $Y allocated"
├── Trend: month-over-month per team
├── Breakdown: by service, by environment
    ↓
Monthly PDF report → finance → journal entries to cost centers
```

**Rollout strategy:**

```
Month 1-2: Showback (reports only, no financial impact)
├── Teams see their costs, ask questions, fix tagging gaps
├── Finance validates the model makes sense
└── Adjust allocation rules based on feedback

Month 3: Chargeback lite (charge direct costs only)
├── Easy to attribute, no disputes
└── Shared costs still centrally funded

Month 4+: Full chargeback (direct + shared allocation)
├── Teams now feel complete cost
└── Drives optimization behavior
```

| Evaluates | Demonstrates |
|-----------|-------------|
| Fair allocation thinking | Different methods for different shared costs |
| Practical rollout | Phased (showback → chargeback), not big bang |
| Tooling pipeline | CUR → Glue → Athena → QuickSight (real AWS stack) |
| Business awareness | Knows finance needs journal entries, not just dashboards |

---

## Scenario 3: Optimizing a $500K/Month Bill

### Question

> "Your enterprise spends $500K/month on AWS. The CFO wants a 20% reduction ($100K savings) without impacting performance or reliability. Where do you start?"

### Answer

**The 80/20 approach - find the big levers first:**

```
Step 1: Identify top 5 cost drivers (usually 70-80% of spend)
  Cost Explorer → group by service:
  ├── EC2: $200K (40%)
  ├── RDS: $100K (20%)
  ├── Data Transfer: $60K (12%)
  ├── S3: $40K (8%)
  └── Other: $100K (20%)

Step 2: Attack each with specific strategies:
```

**EC2 ($200K → target $140K, save $60K):**

```
Action 1: Savings Plans coverage
├── Current: 30% covered by SP/RI
├── Target: 75% coverage
├── Compute SP for stable baseline workloads
├── Savings: 66% discount on covered portion
└── Estimated save: $40K/month

Action 2: Right-sizing (Compute Optimizer)
├── Scan: 500 instances
├── Finding: 120 instances using < 20% CPU average
├── Action: downsize from xlarge → large (50% cost reduction)
├── Estimated save: $10K/month
└── Use Graviton where supported: additional 20% savings

Action 3: Dev/test shutdown (non-prod)
├── 80 instances running 24/7 in dev (only used 8am-6pm)
├── Lambda scheduler: stop at 7pm, start at 7am (save 60%)
├── Estimated save: $8K/month
└── Weekends off: additional savings

Action 4: Spot for fault-tolerant workloads
├── Batch processing: 20 instances → Spot (70% discount)
├── CI/CD agents: move to Spot
└── Estimated save: $5K/month
```

**RDS ($100K → target $80K, save $20K):**

```
Action 1: Reserved Instances for production databases
├── 5 production RDS instances running 24/7
├── 1-year all-upfront RI: 40% discount
└── Estimated save: $12K/month

Action 2: Dev databases → Aurora Serverless v2
├── Dev DBs idle 80% of time but pay for always-on
├── Serverless scales to zero on idle
└── Estimated save: $5K/month

Action 3: Storage optimization
├── Old snapshots: delete manual snapshots > 90 days
├── GP3 instead of GP2 (configure IOPS independently)
└── Estimated save: $3K/month
```

**Data Transfer ($60K → target $40K, save $20K):**

```
Action 1: VPC endpoints (gateway) for S3/DynamoDB
├── Currently traffic goes through NAT Gateway ($0.045/GB processing)
├── S3 gateway endpoint: free
├── Estimated save: $8K/month (NAT processing fees eliminated)

Action 2: CloudFront for API responses
├── Cacheable API responses going through NAT
├── CloudFront: cheaper data transfer + caching
└── Estimated save: $5K/month

Action 3: Consolidate cross-AZ traffic
├── Services calling across AZs unnecessarily
├── Move tightly-coupled services to same AZ where possible
└── Estimated save: $4K/month

Action 4: Compress data in transit
├── Enable gzip on API responses, S3 transfers
└── Estimated save: $3K/month
```

**Summary:**

```
EC2 savings:          $63K/month
RDS savings:          $20K/month
Data Transfer savings: $20K/month
────────────────────────────────
Total:                $103K/month (20.6% reduction) ✓

Timeline:
├── Week 1-2: SP/RI purchases (biggest immediate impact)
├── Week 3-4: Right-sizing + VPC endpoints
├── Month 2: Dev shutdown schedules + Spot migration
└── Month 3: Aurora Serverless migration + CloudFront
```

| Evaluates | Demonstrates |
|-----------|-------------|
| Systematic approach | Top cost drivers first, not random optimization |
| Specific savings | Dollar amounts per action, not vague "optimize" |
| No reliability impact | SP/RI = same performance. Right-sizing = validated by Optimizer |
| Quick wins vs longer projects | SP purchase = day 1 savings. Migration = month 2-3 |
| Data transfer knowledge | VPC endpoints, CloudFront, cross-AZ - often overlooked |

---

## Scenario 4: Savings Plans Strategy for Multi-Account Org

### Question

> "You have 200 accounts with mixed workloads: EC2, Fargate, Lambda. Total compute spend is $300K/month. How do you design the Savings Plans strategy? Where do you purchase them? How do you decide coverage?"

### Answer

**Key principle: Savings Plans purchased in any account apply across the ENTIRE Organization (by default).**

```
Purchase strategy:

Step 1: Analyze baseline (steady-state) usage
  aws ce get-savings-plans-purchase-recommendation \
    --savings-plan-type COMPUTE_SP \
    --term-in-years ONE_YEAR \
    --payment-option NO_UPFRONT \
    --lookback-period SIXTY_DAYS

Step 2: Determine coverage layers

  $300K/month total compute:
  ├── $180K = steady (always running, never varies) → commit to this
  ├── $70K = predictable variation (scales up/down with traffic)
  └── $50K = spiky/unpredictable → leave on-demand

  Target: commit to 60% ($180K) as Savings Plans
  Leave 40% on-demand for flexibility
```

**What to buy:**

```
Layer 1: Compute Savings Plan - $120K/month commitment
├── Covers: EC2, Fargate, Lambda across ALL accounts/regions
├── Flexibility: any instance family, any size, any region
├── Discount: ~66%
├── Why: covers the diverse, changing workloads
└── Actual cost: $120K commitment saves ~$80K vs on-demand

Layer 2: EC2 Instance SP - $60K/month commitment
├── Covers: specific EC2 instance families (m5, c5, r5)
├── Locked to region (but flexible on size)
├── Discount: ~72% (deeper than Compute SP)
├── Why: stable EC2 workloads that won't change family
└── Applied AFTER Compute SP (stacks)

Total committed: $180K/month
On-demand remaining: $120K/month
Effective discount: ~35% overall ($105K/month savings)
Annual savings: $1.26M
```

**Where to purchase:**

```
Option A: Management account (recommended)
├── Applies to ALL accounts automatically
├── Centralized management (one place to track)
├── Finance buys, benefit shared
└── Use this for Compute SP (broad coverage)

Option B: Specific account
├── Applied to that account first, overflow to others
├── Use when: one account dominates spend
└── Use this for EC2 Instance SP (targeted)

Best practice:
├── Compute SP → buy in management account (org-wide benefit)
└── EC2 Instance SP → buy in the high-spend account (maximizes discount)
```

**Monitoring coverage:**

```
aws ce get-savings-plans-coverage \
  --time-period Start=2026-07-01,End=2026-07-31 \
  --granularity MONTHLY

Target coverage: 60-80%
If < 60%: you're overpaying (buy more SP)
If > 90%: you're over-committed (risky if workloads shrink)

AWS Budget: "SP Coverage Budget"
├── Alert if coverage drops below 60% (buy more)
└── Review quarterly: are we over/under committed?
```

| Evaluates | Demonstrates |
|-----------|-------------|
| SP mechanics | Knows Compute vs EC2 Instance SP trade-offs |
| Org-wide application | Purchases in management account benefit all |
| Layered strategy | Compute SP (broad) + EC2 SP (deep) stacked |
| Not over-committing | 60% coverage, not 100% (leaves flexibility) |
| Monitoring | Coverage budgets, quarterly review cycle |

---

## Scenario 5: Cost-Aware Architecture Review

### Question

> "A team submits a TAD for a new microservice. Their design uses: 3x m5.4xlarge EC2 (always on), RDS Multi-AZ db.r5.2xlarge, NAT Gateway in 3 AZs, ElastiCache cluster with 3 nodes, and they estimate $25K/month. During your architecture review, what cost-related questions do you ask and what alternatives might you suggest?"

### Answer

**Cost review checklist for TAD:**

```
Question 1: "Why EC2 instead of containers/serverless?"
├── 3x m5.4xlarge 24/7 = $1.47/hr × 3 × 730 = $3,220/month
├── If traffic is variable: Fargate spot or Lambda could be 70% cheaper
├── If traffic is steady: fine, but should be on Savings Plan
└── Ask: "What's your peak vs average CPU? Traffic pattern?"

Question 2: "Do you need Multi-AZ RDS?"
├── db.r5.2xlarge Multi-AZ = ~$1,500/month
├── For dev/staging: Single-AZ saves 50%
├── For prod: Multi-AZ correct, but is r5.2xlarge right-sized?
├── Ask: "What's your expected data size, connections, query pattern?"
└── Suggest: Aurora Serverless v2 if traffic varies (pay per ACU, scale to zero)

Question 3: "Why NAT Gateway in 3 AZs?"
├── 3 NAT Gateways = $0.045/hr × 3 × 730 + data processing = ~$300/month + $0.045/GB
├── For a single microservice: one NAT is usually enough (cross-AZ is pennies)
├── Better: do you even need NAT? What's going to internet?
├── If only calling AWS services: VPC endpoints eliminate NAT entirely
└── Ask: "What external endpoints do you call?"

Question 4: "Is ElastiCache necessary?"
├── 3-node cluster = ~$800/month
├── Ask: "What's your cache hit rate target? What are you caching?"
├── If response caching: CloudFront might be cheaper and simpler
├── If session store: DynamoDB DAX or even DynamoDB might suffice
└── If truly high-throughput, low-latency: ElastiCache justified

Question 5: "What's your data transfer model?"
├── Cross-AZ calls between services: $0.01/GB each way
├── If calling other microservices frequently: consider same-AZ placement
├── If serving to internet: CloudFront reduces origin transfer costs
└── Ask: "What's the expected GB/month in/out?"
```

**Suggested optimizations:**

```
Original estimate: $25K/month

Suggested changes:
├── EC2 → Fargate (if variable traffic): save $1,500
├── Or keep EC2 but use Graviton (m6g): save 20% = $640
├── NAT: 3 → 1 + VPC endpoints for AWS services: save $200 + data fees
├── ElastiCache: validate need, maybe DAX or CloudFront: save $400-800
├── Savings Plan on steady compute: save ~30% on EC2 = $960
└── Total potential savings: $3,700-$4,100/month (15-16%)

Revised estimate: ~$21K/month (validated, optimized)
```

**What I'd write in the TAD review:**

```
Architecture Review Comments:

1. COST: Recommend Graviton instances (m6g.4xlarge) - same performance, 20% cheaper.
   If team proves variable traffic, reconsider Fargate with auto-scaling.

2. COST: Reduce NAT Gateways to 1. Add VPC endpoints for S3, DynamoDB, ECR.
   Only need multi-NAT if single-NAT failure is unacceptable for this service.

3. COST: Validate ElastiCache requirement with load test. If < 10K req/sec,
   DynamoDB DAX or application-level caching may be simpler and cheaper.

4. COST: Commit to Savings Plan for the EC2/Fargate baseline. Will save 30%.
   Ensure team tags resources with CostCenter for tracking.

5. APPROVAL CONDITION: Add "TerminateBy" tag to all non-prod resources.
   Add budget alarm at $30K (120% of estimate) with auto-notification.
```

| Evaluates | Demonstrates |
|-----------|-------------|
| Architecture review skills | Systematic questioning, not nitpicking |
| Cost-aware design | Knows alternatives and their cost implications |
| Not just cutting | Validates requirements before suggesting changes |
| Practical savings | Specific dollar amounts, achievable changes |
| Governance | Budget alarm + tagging as approval conditions |
