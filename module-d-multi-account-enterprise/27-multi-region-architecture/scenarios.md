# Multi-Region Architecture - Scenario-Based Interview Questions

---

## Scenario 1: Global Payments Platform

### Question

> "You're architecting a payments platform processing globally. Requirements: (1) EU transaction data must never leave the EU (GDPR). (2) US customers need sub-100ms API response. (3) Must survive full region failure with < 1 min downtime and < 1 sec data loss. (4) Budget: $2M/year. How do you design this?"

### Answer

**Four constraints → four design decisions:**

**Data residency:** Separate accounts with region-locking SCPs. EU account can only deploy in eu-west-1 + eu-central-1. US account can only deploy in us-east-1 + us-west-2. Geolocation routing guarantees EU users hit EU infra.

**Latency:** US needs active-active (two regions serving traffic). Latency-based routing via Route53. EU can be active-passive (Ireland/Frankfurt are close enough for all EU users).

**RTO/RPO:** Active-active with DynamoDB Global Tables (< 1 sec replication, no failover needed for data). Global Accelerator for instant traffic failover (no DNS TTL delay).

**Architecture:**
```
Global Accelerator (anycast)
├── US: latency-routed between us-east-1 & us-west-2 (active-active)
│   └── DynamoDB Global Table spans both US regions
└── EU: geolocation-locked to eu-west-1, failover to eu-central-1
    └── DynamoDB Global Table spans both EU regions

NO replication between US and EU (GDPR).
```

**Budget:** ~$367K/year (well within $2M). DynamoDB + ECS Fargate + Global Accelerator + Aurora for reference data.

| Evaluates | Demonstrates |
|-----------|-------------|
| Design to constraints | All 4 addressed explicitly |
| Data residency | Separate accounts + SCPs, not just routing |
| Database choice | DynamoDB for active-active, Aurora where relational needed |
| Cost awareness | Estimated within budget |

---

## Scenario 2: Migrating Live System to Multi-Region

### Question

> "You have production e-commerce in us-east-1 (10K orders/hour, Aurora PostgreSQL, ElastiCache, ECS Fargate). Last month a 45-min regional degradation cost $500K. CEO wants multi-region. Zero downtime during migration. How?"

### Answer

**Phased approach (11 weeks):**

**Phase 1 (Week 2-4): Make app multi-region ready**
- Externalize sessions to Redis (remove sticky sessions)
- Move files to S3 (not local disk)
- Use DNS endpoints for DB (not IPs)
- Make background jobs idempotent

**Phase 2 (Week 4-6): Build DR infra**
- VPC in us-west-2 (different CIDR), TGW attachment, endpoints
- ECS cluster (0 tasks), ALB (no targets)

**Phase 3 (Week 6-7): Database replication (zero downtime)**
```bash
# Convert to Global Database - NON-DISRUPTIVE to production
aws rds create-global-cluster --source-db-cluster-identifier payments-prod
# Add secondary region
aws rds create-db-cluster --global-cluster-identifier payments-global --region us-west-2
```

**Phase 4 (Week 7-9): Deploy app in DR, set up Global Accelerator**

**Phase 5 (Week 9-10): Failover drill**
- Remove us-east-1 from GA, verify DR serves traffic
- Promote Aurora, monitor 30 min, fail back

**ROI:** DR costs $84K/year. One prevented outage saves $500K.

| Evaluates | Demonstrates |
|-----------|-------------|
| Live migration expertise | Phased, zero-downtime, no big bang |
| Database knowledge | Aurora Global is non-disruptive to set up |
| Testing discipline | Failover drill before trusting automation |
| Cost justification | $84K/year vs $500K/outage |

---

## Scenario 3: Multi-Region with Compliance Isolation

### Question

> "Your company operates in US, EU, and APAC. Each region has different data protection laws. Some data can be replicated globally (product catalog), some must stay regional (customer PII). Design the multi-region data architecture."

### Answer

**Data classification drives architecture:**

```
Tier 1: Global data (product catalog, pricing, config)
├── DynamoDB Global Table: replicated to ALL regions
├── S3 + CloudFront: static assets served globally
└── Low sensitivity, high availability needed

Tier 2: Regional data (customer PII, transactions, health data)
├── Aurora: regional only, NO cross-region replication
├── DR: within same geographic boundary only
│   ├── US data: us-east-1 → DR: us-west-2
│   ├── EU data: eu-west-1 → DR: eu-central-1
│   └── APAC data: ap-southeast-1 → DR: ap-northeast-1
└── Enforced by: separate accounts + region-locking SCPs

Tier 3: Shared metadata (user directory, auth tokens)
├── Cognito: regional with global sign-in (user pool per region)
├── Session tokens: valid globally (JWT, no server-side state)
└── User profile sync: event-driven, filtered (no PII in sync)
```

**Account structure:**
```
├── Account: global-services-prod (all regions allowed)
│   └── Product catalog, config, static assets
├── Account: customers-us-prod (SCP: US only)
├── Account: customers-eu-prod (SCP: EU only)
└── Account: customers-apac-prod (SCP: APAC only)
```

**Cross-region communication (without moving PII):**
```
US customer places order → US account processes
  → Publishes event: {orderId, productId, amount} (no PII)
  → Global analytics account receives event
  → Analytics never sees customer name/address
```

| Evaluates | Demonstrates |
|-----------|-------------|
| Data classification | Not all data treated the same |
| Compliance depth | Regional DR stays within boundary |
| Architecture pragmatism | Global for catalog, regional for PII |
| Event-driven design | Cross-region communication without moving PII |

---

## Scenario 4: Failover Gone Wrong

### Question

> "Your team executed a DR failover to us-west-2 during a us-east-1 issue. After failover: (1) Application works but latency doubled. (2) Some customers see stale data. (3) Background jobs ran twice causing duplicate charges. (4) After us-east-1 recovered, the team doesn't know how to fail BACK. What went wrong and how do you prevent each issue?"

### Answer

**Issue 1: Latency doubled**
```
Root cause: Application calls third-party APIs in us-east-1 region.
            Payment processor endpoint hardcoded to us-east-1.
            After failover, app in us-west-2 crosses regions for every API call.

Prevention:
├── Audit all external dependencies during DR planning
├── Register multi-region endpoints with third-party providers
├── Use regional endpoints: payments.us-west-2.provider.com
└── Test latency from DR region to ALL dependencies before go-live
```

**Issue 2: Stale data**
```
Root cause: ElastiCache in DR was cold (Global Datastore not configured).
            App fell back to database for every read → correct but slow.
            Some responses served from stale local caches in app layer.

Prevention:
├── ElastiCache Global Datastore (keeps DR cache warm)
├── Invalidate application-level caches on failover
├── Accept cache miss storm on failover (pre-warm strategy)
└── Test: measure cache hit rate in DR during drills
```

**Issue 3: Duplicate charges**
```
Root cause: Background job queue (SQS) in us-east-1 had in-flight messages.
            Same jobs also existed in DR SQS (event replicated).
            When east recovered, original queue retried = double processing.

Prevention:
├── Idempotency keys on ALL payment operations
├── DynamoDB conditional write: if transactionId exists → skip
├── On failover: pause/purge the primary region's queue
└── Never process from both regions simultaneously for writes
```

**Issue 4: Can't fail back**
```
Root cause: Aurora was promoted in us-west-2 (now primary).
            Original us-east-1 cluster is orphaned (no replication).
            No documented process to reverse replication direction.

Prevention:
├── Documented fail-BACK runbook (not just fail-over)
├── After promoting west: re-establish replication west → east
├── Validate east is caught up (replication lag = 0)
├── Fail back during low-traffic window (planned, not rushed)
└── Drill both directions quarterly
```

| Evaluates | Demonstrates |
|-----------|-------------|
| Post-failure analysis | Identified root cause for each symptom |
| Real-world experience | These are actual DR problems, not theoretical |
| Prevention mindset | Not just "fix it" but "prevent recurrence" |
| Idempotency | Critical for financial systems |

---

## Scenario 5: Cost-Optimizing Multi-Region

### Question

> "Your multi-region active-active setup costs $45K/month. Finance says it's too expensive for a platform that had ONE outage in 2 years. They want to cut to $25K without significantly increasing risk. What do you propose?"

### Answer

**Current state analysis:**
```
$45K/month active-active:
├── Compute (both regions full capacity): $15K
├── Aurora Global (writer + replica + instances): $10K
├── ElastiCache (full cluster both regions): $5K
├── Data transfer (replication): $4K
├── TGW + networking: $3K
├── NAT Gateways (both regions): $2K
├── ALB + Global Accelerator: $2K
├── S3 + CRR: $2K
└── Other: $2K
```

**Proposed: Convert from Active-Active to Warm Standby ($25K target)**

```
Change 1: DR compute from full-scale to minimum (save $10K)
├── Primary: 10 ECS tasks (unchanged)
├── DR: reduce from 10 → 2 tasks (enough to stay warm, scale on failover)
└── Auto-scaling policy: scale to 10 within 3 minutes on health check fail

Change 2: Drop Global Accelerator, use Route53 failover (save $1.5K)
├── Accept 60-sec DNS failover instead of instant
├── For ONE outage in 2 years, this is acceptable risk
└── RTO goes from ~10 sec to ~90 sec (still < 2 min)

Change 3: ElastiCache - drop Global Datastore, use smaller DR (save $3K)
├── Accept cold cache on failover (cache rebuilds in ~5 min)
├── App still works (just slower for first few minutes)
└── For one outage in 2 years, acceptable

Change 4: Aurora - keep Global (this is non-negotiable for RPO)
├── Can't cut this - it's your data safety
└── But: downsize DR reader instances (save $1.5K)

Change 5: NAT in DR - remove until failover (save $1K)
├── DR tasks only need outbound on failover
├── Create NAT as part of failover automation
└── Adds 2 min to failover (acceptable)
```

**Result:**
```
After optimization: ~$26K/month
├── Compute: $8K (DR reduced)
├── Aurora Global: $8.5K (DR instances smaller)
├── ElastiCache: $2K (no global datastore)
├── Data transfer: $3K (less replication)
├── Networking: $2.5K (no GA, NAT only primary)
├── Other: $2K
└── Savings: $19K/month ($228K/year)

Trade-offs accepted:
├── RTO: 10 sec → 90 sec (still excellent)
├── Cache: warm → cold on failover (5 min to rebuild)
├── Compute scale-up: instant → 3 min
└── Risk: minimal increase for ONE outage in 2 years
```

| Evaluates | Demonstrates |
|-----------|-------------|
| Cost optimization skills | Specific line items, not vague "reduce stuff" |
| Risk vs cost trade-off | Quantified what you're giving up |
| Business context | One outage in 2 years justifies warm standby over active-active |
| Protected the critical part | Aurora replication is non-negotiable (data safety) |
| Practical numbers | Real monthly costs, not hand-wavy |
