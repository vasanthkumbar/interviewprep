# AWS Well-Architected Framework - 6 Pillars + Real Scenarios

---

## The 6 Pillars

```
1. OPERATIONAL EXCELLENCE
   ├── "Can you run and monitor it effectively?"
   ├── IaC (Terraform/CDK), CI/CD, runbooks
   ├── Monitoring, alerting, incident response
   ├── Post-mortems, continuous improvement
   └── YOUR EXAMPLE: Jenkins pipelines, CloudWatch, on-call

2. SECURITY
   ├── "Is it protected at every layer?"
   ├── IAM least privilege, encryption, zero trust
   ├── SCPs, GuardDuty, CloudTrail, WAF
   ├── Data protection, compliance
   └── YOUR EXAMPLE: landing zone security, KMS, permission boundaries

3. RELIABILITY
   ├── "Does it recover from failure automatically?"
   ├── Multi-AZ, auto-scaling, health checks
   ├── DR strategy (warm standby), Route53 failover
   ├── Chaos testing, fault isolation
   └── YOUR EXAMPLE: Aurora Global DB, RPO<5min, RTO<15min

4. PERFORMANCE EFFICIENCY
   ├── "Are you using the RIGHT resources for the job?"
   ├── Right-sizing (don't over-provision)
   ├── Caching (ElastiCache), CDN (CloudFront)
   ├── Serverless where appropriate (Lambda)
   └── YOUR EXAMPLE: cache in front of DB, Graviton instances

5. COST OPTIMIZATION
   ├── "Are you spending only what you need?"
   ├── Right-sizing, Reserved Instances, Savings Plans
   ├── Spot for non-critical, turn off dev at night
   ├── Tag everything, cost attribution per team
   └── YOUR EXAMPLE: $300K saved, single NAT in dev, Haiku vs Sonnet

6. SUSTAINABILITY
   ├── "Are you minimizing environmental impact?"
   ├── Right-size (don't waste compute)
   ├── Graviton (ARM = more efficient per watt)
   ├── Serverless (no idle resources)
   └── YOUR EXAMPLE: JD mentions "sustainability-driven footprint reduction"
```

---

## How You Use It

```
DESIGN TIME:
├── Every TAD has a section per pillar
├── "How does this design address reliability? Security? Cost?"
├── Architecture Review Board won't approve without all six

PRODUCTION:
├── Before launch: formal Well-Architected review
├── Quarterly: re-review existing workloads
├── AWS Well-Architected Tool: answer questions, identify risks
├── Findings → backlog → prioritize → fix
└── Continuous, not one-time

YOUR LINE:
"Well-Architected is my architecture governance framework. Every TAD 
addresses all six pillars. Before production, formal review. Quarterly 
re-reviews. It's continuous validation - not a checkbox."
```

---

## 5 Real-World Scenarios (Detailed)

---

### Scenario 1: New Microservice Launch - Architecture Review Catches Gaps

```
SITUATION:
├── Payments team wants to launch new "refund processing" microservice
├── They submit a TAD for Architecture Review Board approval
├── You review against Well-Architected pillars

WHAT YOU FOUND (reviewing their TAD):

OPERATIONAL EXCELLENCE: ⚠️ GAPS
├── ❌ No runbook for on-call (what if refund service fails at 3AM?)
├── ❌ No deployment rollback strategy defined
├── ✅ CI/CD pipeline exists (Jenkins)
├── ✅ CloudWatch logs configured
FIX: "Add runbook. Define rollback: if error rate >5% for 3 min, 
     auto-rollback via CodeDeploy. Submit updated TAD."

SECURITY: ⚠️ GAPS
├── ❌ Database credentials hardcoded in environment variable
├── ❌ No WAF on public-facing ALB
├── ❌ Security group allows 0.0.0.0/0 on port 443 (should be CloudFront IPs only)
├── ✅ TLS in transit
├── ✅ Encryption at rest (RDS)
FIX: "Move secrets to Secrets Manager. Add WAF with managed rules.
     Restrict SG to CloudFront prefix list."

RELIABILITY: ⚠️ GAPS
├── ❌ Single AZ deployment (no Multi-AZ)
├── ❌ No health check grace period (new pods killed before ready)
├── ❌ No circuit breaker on downstream dependency
├── ✅ Auto-scaling configured
FIX: "Deploy across 3 AZs. Add health check grace period 60s.
     Add circuit breaker (Istio/Resilience4j) for payment gateway dependency."

PERFORMANCE EFFICIENCY: ✅ OK
├── ✅ ElastiCache for frequent lookups
├── ✅ Right-sized instances (load tested)
├── ✅ Connection pooling (RDS Proxy)

COST OPTIMIZATION: ⚠️ MINOR
├── ❌ Dev environment runs 24/7 (same size as prod)
├── ✅ Prod right-sized
FIX: "Scale dev to zero at night. Single NAT in dev. Save $200/month."

SUSTAINABILITY: ✅ OK
├── ✅ Graviton instances selected
├── ✅ Auto-scaling (no idle over-provision)

OUTCOME:
├── TAD sent back with 8 findings
├── Team fixes in 3 days
├── Re-review: all clear
├── Approved for production launch
└── YOUR VALUE: prevented potential outage (single AZ) + security incident (hardcoded creds)
```

---

### Scenario 2: Production Outage - Well-Architected Would Have Prevented It

```
SITUATION:
├── Friday 6PM: "Orders" microservice goes down
├── Impact: customers can't place orders. Revenue loss $50K/hour.
├── Duration: 4 hours before full recovery
├── Root cause: single point of failure not caught in review

WHAT HAPPENED:
├── Orders service depends on an external payment gateway
├── Payment gateway had a 30-minute outage
├── Orders service had NO circuit breaker
├── Every request queued up, waiting for payment gateway (timeout 30s)
├── Thread pool exhausted → entire service crashed
├── Auto-scaling kicked in → new pods also crashed (same problem)
├── Cascading: orders down → inventory stuck → notifications backed up
└── 4 hours to identify, implement circuit breaker, deploy, recover

WELL-ARCHITECTED REVIEW WOULD HAVE CAUGHT:

RELIABILITY PILLAR:
├── Question: "How do you handle dependency failures?"
├── Expected: "Circuit breaker pattern. If dependency fails, 
│             fail fast with graceful degradation."
├── Their answer would have been: "We don't handle it"
├── Finding: HIGH RISK - no fault isolation from external dependency
└── Fix (pre-production): implement circuit breaker
    ├── After 5 failures in 30s → open circuit
    ├── Return cached response or "try again later"
    ├── Don't let downstream failure cascade upstream
    └── 2 days to implement. Would have prevented 4-hour outage.

POST-MORTEM ACTIONS:
├── Mandatory: all services must have circuit breakers on external deps
├── Added to TAD template: "External Dependencies" section
│   "List all external dependencies. For each: timeout, retry, circuit breaker, fallback."
├── Architecture Review Board: now checks dependency resilience
├── Quarterly chaos test: simulate payment gateway failure
└── Estimated save: $200K (avoided future similar outages)

YOUR INTERVIEW LINE:
"After a cascading failure caused by missing circuit breakers, I updated 
our architecture review process. Added 'External Dependencies' as a mandatory 
TAD section. Every dependency must have: defined timeout, retry with backoff, 
circuit breaker, and graceful degradation path. Well-Architected reliability 
pillar - fault isolation is the principle."
```

---

### Scenario 3: Cost Optimization Review - Found $300K in Waste

```
SITUATION:
├── Quarterly Well-Architected review for cost optimization
├── Cloud bill: $1.2M/month across 300 accounts
├── Leadership: "Can we reduce without impacting service?"
├── You run the review

WHAT YOU FOUND:

FINDING 1: Dev/Test running 24/7 ($80K/month waste)
├── 150 dev instances running nights and weekends
├── Nobody uses them 6PM-8AM (60% of the time)
├── Fix: auto-stop schedule (Lambda + EventBridge)
│   Stop at 7PM, start at 8AM. Weekends off.
├── Saving: $48K/month

FINDING 2: Over-provisioned RDS ($40K/month waste)
├── 12 databases on db.r5.2xlarge (8 vCPU, 64GB RAM)
├── Actual usage: 15% CPU average, 20GB RAM
├── Fix: downsize to db.r5.large (2 vCPU, 16GB)
│   For 8 databases (4 are genuinely busy, keep them)
├── Saving: $25K/month

FINDING 3: No Savings Plans ($60K/month opportunity)
├── Steady-state compute: 200 instances always running
├── All on-demand pricing (most expensive)
├── Fix: 1-year Compute Savings Plan (30% discount)
│   Covers baseline. On-demand for bursts only.
├── Saving: $60K/month

FINDING 4: Orphaned resources ($15K/month waste)
├── 47 unattached EBS volumes (snapshots exist, nobody uses them)
├── 23 idle Elastic IPs ($3.65/month each unused)
├── 8 empty ALBs (no targets, leftover from decomm)
├── Fix: identify owners → confirm delete → clean up
├── Saving: $15K/month

FINDING 5: NAT Gateway data processing ($30K/month)
├── 500TB/month through NAT gateways ($0.045/GB = $22.5K)
├── Cause: pulling ECR images through NAT (every pod restart)
├── Fix: VPC endpoint for ECR (free for data, $7/endpoint/month)
├── Saving: $20K/month

TOTAL MONTHLY SAVING: $168K/month = ~$2M/year
ANNUAL COMMITMENT: $300K (Savings Plans upfront)
NET ANNUAL SAVING: $1.7M

PRESENTED TO:
├── Director: findings + implementation plan
├── Finance: projected savings over 12 months
├── Teams: "here's what changes, here's the timeline"
└── Implemented over 6 weeks (phased, validated each step)

YOUR INTERVIEW LINE:
"Quarterly cost optimization review using Well-Architected. Found $168K/month 
in waste: dev running 24/7, over-provisioned RDS, no Savings Plans, orphaned 
resources, and NAT data processing. Implemented fixes over 6 weeks. 
$2M annual saving. This is why regular WA reviews matter - drift accumulates."
```

---

### Scenario 4: Security Pillar - Responding to a GuardDuty Finding

```
SITUATION:
├── Tuesday 2PM: GuardDuty alert fires
├── Finding: "UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS"
├── Translation: someone took EC2 instance credentials and used them 
│   from OUTSIDE AWS (internet). This means credentials were stolen.
├── Severity: HIGH

RESPONSE (Security Pillar - Incident Response):

MINUTE 0-5: DETECT + TRIAGE
├── Alert from GuardDuty → Security Hub → PagerDuty → on-call engineer
├── You see: instance i-abc123 in account 456789
├── Credential used from IP: 203.0.113.50 (not AWS, external)
├── API calls made: s3:ListBuckets, s3:GetObject (data exfil attempt)
└── SEVERITY: HIGH. Possible data breach.

MINUTE 5-15: CONTAIN
├── Isolate the instance:
│   ├── Change security group → deny all inbound/outbound
│   ├── Instance can't communicate with anything
│   └── Don't terminate (need for forensics)
├── Revoke the compromised credentials:
│   ├── IAM: add deny-all policy to instance role
│   ├── Or: revoke older session tokens (time-bounded)
│   └── New API calls with stolen creds → fail immediately
├── Snapshot the EBS volume (forensics evidence)
└── Notify: security team lead, Director, compliance

MINUTE 15-60: INVESTIGATE
├── CloudTrail: what did the attacker do?
│   ├── Listed all S3 buckets (reconnaissance)
│   ├── Downloaded 3 objects from "reports-bucket"
│   ├── Tried to access other accounts (denied by SCP)
│   └── Total: 10 API calls over 5 minutes before contained
├── How were credentials stolen?
│   ├── Check instance: was it internet-facing? (yes - mistake)
│   ├── Check IMDSv2: was it enforced? (no - IMDSv1 vulnerable to SSRF)
│   ├── Root cause: app had SSRF vulnerability
│   │   Attacker sent: http://169.254.169.254/latest/meta-data/iam/security-credentials/
│   │   Got: temporary credentials from instance metadata
│   └── Fix: enforce IMDSv2 (blocks SSRF credential theft)
├── Data impact assessment:
│   ├── 3 objects downloaded - what were they?
│   ├── Internal reports (no PCI/PII) → impact LOW
│   └── If PCI/PII: trigger breach notification process

HOUR 1-24: REMEDIATE
├── Immediate: enforce IMDSv2 on ALL instances (SCP + Config rule)
├── Fix SSRF vulnerability in application code
├── Audit: any other instances without IMDSv2? (found 12 → fixed)
├── Add Config rule: non-compliant if IMDSv1 allowed
├── SCP: deny ec2:RunInstances if HttpTokens != required
└── Updated architecture standard: IMDSv2 mandatory in all launch templates

POST-MORTEM (48 hours):
├── Timeline documented
├── Root cause: SSRF + IMDSv1 allowed
├── Why it wasn't caught: no WA review on that workload
├── Actions: IMDSv2 everywhere, quarterly WA security review
├── Shared: engineering all-hands (anonymized)
└── Tested: re-ran attack scenario → blocked by IMDSv2

YOUR INTERVIEW LINE:
"GuardDuty detected credential exfiltration - SSRF attack stole instance 
credentials via IMDSv1. Contained in 15 minutes: isolated instance, revoked 
creds, preserved evidence. Root cause: IMDSv2 not enforced. Remediation: 
SCP denying instances without IMDSv2, Config rule for detection, updated 
all launch templates. Well-Architected security review would have caught 
this pre-production - now it's part of our mandatory checklist."
```

---

### Scenario 5: Performance Efficiency - Solving a Latency Problem

```
SITUATION:
├── Product team reports: "checkout page takes 8 seconds to load"
├── SLA: page load < 2 seconds
├── Losing customers: 40% abandon rate above 3 seconds
├── Revenue impact: estimated $500K/month lost sales
└── You investigate using Well-Architected performance efficiency lens

INVESTIGATION:

STEP 1: Where is time spent? (X-Ray traces)
├── Total: 8.2 seconds
├── Breakdown:
│   ├── DNS + TLS: 200ms (normal)
│   ├── CloudFront: 50ms (cache HIT for static) ✅
│   ├── ALB → App: 100ms ✅
│   ├── App logic: 300ms ✅
│   ├── Database query 1 (product details): 150ms ✅
│   ├── Database query 2 (pricing): 4,200ms ❌❌❌ (HERE)
│   ├── Database query 3 (inventory): 2,800ms ❌❌ (HERE)
│   └── External API (tax calculation): 400ms ✅
├── ROOT CAUSE: two database queries are catastrophically slow
└── Combined: 7 seconds of 8.2 total

STEP 2: Why are those queries slow?
├── Query 2 (pricing): full table scan (missing index)
│   ├── Table: 50M rows, no index on (product_id, region, date)
│   ├── Every checkout: scans all 50M rows
│   └── Fix: add composite index → 15ms (from 4,200ms)
│
├── Query 3 (inventory): hitting primary for reads
│   ├── Inventory check: read-heavy (1000 reads/sec)
│   ├── All going to PRIMARY database (write + read contention)
│   └── Fix: route reads to READ REPLICA → 50ms (from 2,800ms)
│
├── BONUS: these results are SAME for everyone
│   ├── Product X pricing: same for all users in same region
│   ├── Inventory: changes every 5 min (not every second)
│   └── Fix: CACHE in ElastiCache (TTL: 5 min)
│       Cache hit: 1ms. 95% of requests served from cache.

STEP 3: Implement fixes
├── Week 1: add database index (immediate, no code change)
│   Result: pricing query 4,200ms → 15ms ✅
├── Week 1: route reads to replica (connection string change)
│   Result: inventory query 2,800ms → 50ms ✅
├── Week 2: add ElastiCache layer
│   Result: 95% cache hit rate → 1ms for cached data ✅
└── Week 3: validated end-to-end

RESULT:
├── Before: 8.2 seconds
├── After: 800ms (DNS + TLS + app + cache hit)
├── SLA met: < 2 seconds ✅
├── Abandon rate: 40% → 8% (normal)
├── Revenue recovered: ~$500K/month
└── Cost of fix: $200/month (ElastiCache + read replica already existed)

WELL-ARCHITECTED WOULD HAVE CAUGHT:
├── Performance efficiency pillar asks:
│   "How do you monitor to ensure performance?"
│   "How do you use caching?"
│   "How do you use read replicas?"
├── If reviewed pre-production:
│   ├── "No caching layer" → HIGH RISK finding
│   ├── "All reads to primary" → MEDIUM RISK finding
│   └── "No indexing strategy documented" → MEDIUM RISK finding
└── Would have been designed correctly from Day 1

YOUR INTERVIEW LINE:
"Checkout was 8 seconds - killing conversion. X-Ray showed two database 
queries taking 7 seconds combined: missing index and read contention on 
primary. Fixed with: composite index (4s→15ms), read replica routing 
(2.8s→50ms), and ElastiCache for repeated lookups (95% hit rate, 1ms). 
Total: 8.2s → 800ms. $500K/month revenue recovered. Cost: $200/month for 
cache. Well-Architected performance review would have caught this pre-launch."
```

---

## Interview Summary

```
WHEN ASKED "How do you ensure architecture quality?":

"Well-Architected Framework. Six pillars reviewed at every stage:
- Design time: TAD includes a section per pillar
- Pre-production: formal review, findings must be resolved
- Production: quarterly re-reviews, continuous improvement
- Post-incident: map root cause to which pillar was weak

Real examples:
- Security: IMDSv2 gap caught by GuardDuty → now mandatory via SCP
- Reliability: missing circuit breaker caused cascade → now required in TAD
- Performance: uncached DB queries → 8s page load → fixed to 800ms
- Cost: quarterly review found $168K/month waste → $2M/year saved
- Operational: no runbook → 4-hour recovery → now mandatory before launch

It's not a checkbox. It's how we govern architecture across 300 accounts."
```
