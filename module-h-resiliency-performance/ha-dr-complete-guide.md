# HA / DR (High Availability & Disaster Recovery) - Complete Guide

---

## The Difference

```
HA (High Availability):
├── System stays UP even when components fail
├── AUTOMATIC failover (no human intervention)
├── Within ONE REGION (multi-AZ)
├── Goal: 99.9% - 99.99% uptime
├── Example: DB in AZ-A dies → AZ-B takes over in 30 seconds
└── Design for this in EVERY workload

DR (Disaster Recovery):
├── System recovers after MAJOR failure (entire region gone)
├── May need human decision ("declare disaster")
├── Between REGIONS (eu-west-1 → eu-west-2)
├── Goal: recover within agreed RPO/RTO
├── Example: eu-west-1 outage → failover to eu-west-2
└── Design for CRITICAL workloads only (cost)
```

---

## RPO and RTO

```
RPO (Recovery Point Objective):
├── How much DATA can you LOSE?
├── RPO = 0: zero data loss (synchronous replication)
├── RPO = 1 hour: can lose up to 1 hour of data
├── RPO = 24 hours: daily backups
└── Lower RPO = more expensive

RTO (Recovery Time Objective):
├── How LONG until you're back up?
├── RTO = 0: instant (active-active)
├── RTO = 15 min: warm standby
├── RTO = 4 hours: pilot light
├── RTO = 24 hours: backup/restore
└── Lower RTO = more expensive

YOUR NUMBERS (from resume):
├── RPO < 5 min
├── RTO < 15 min
└── = WARM STANDBY strategy
```

---

## The 4 DR Strategies

```
| STRATEGY       | RTO      | RPO      | COST  | COMPLEXITY  |
|----------------|----------|----------|-------|-------------|
| Backup/Restore | 24 hours | 24 hours | $     | Low         |
| Pilot Light    | 1-4 hours| Minutes  | $$    | Medium      |
| Warm Standby   | 5-15 min | < 5 min  | $$$   | Medium-High |
| Active-Active  | ~0       | 0        | $$$$  | High        |

1. BACKUP/RESTORE (cheapest):
├── Daily backups → store in DR region (S3 CRR)
├── On disaster: restore from backup, rebuild infra
├── RTO: hours. RPO: last backup.
├── Cost: just storage
└── Use for: non-critical, dev/test

2. PILOT LIGHT (core stays on):
├── DR: only DB replica running (keeps data synced)
├── Everything else OFF
├── On disaster: spin up compute, attach DB, update DNS
├── RTO: 1-4 hours. RPO: minutes.
├── Cost: just DB replica
└── Use for: important but not revenue-critical

3. WARM STANDBY (your approach):
├── DR: EVERYTHING running but SMALLER
│   ├── Database: Aurora Global (read replica)
│   ├── Compute: EKS 2 pods (not 10)
│   ├── ALB: running, health checks pass
│   └── All infra exists, just scaled down
├── On disaster: scale up, promote DB, flip DNS
├── RTO: 5-15 min. RPO: < 5 min.
├── Cost: ~30-40% of primary
└── Use for: production revenue-critical (YOUR setup)

4. ACTIVE-ACTIVE (most expensive):
├── BOTH regions 100% capacity, both serve traffic
├── Route53 latency/weighted routing
├── On disaster: nothing to do (other region already serving)
├── RTO: ~0. RPO: 0.
├── Cost: 2x everything
├── Complexity: data consistency across regions is HARD
└── Use for: global, zero-tolerance (banking, trading)
```

---

## Your HA Architecture (Multi-AZ)

```
EVERY component across at least 2 AZs:

COMPUTE:
├── EKS nodes: 3 AZs (node groups per AZ)
├── Pods: anti-affinity (replicas in different AZs)
├── ASG: min 2, across all AZs
├── AZ-A dies: AZ-B/C continue. Automatic.
└── ALB: routes only to healthy targets

DATABASE:
├── Aurora: Multi-AZ (auto-failover < 30 seconds)
├── DynamoDB: Multi-AZ built-in
└── ElastiCache Redis: Multi-AZ with auto-failover

NETWORKING:
├── ALB: spans all AZs automatically
├── NAT Gateway: one per AZ (AZ failure isolated)
├── Subnets: 3 private + 3 public (one per AZ)
└── TGW: multi-AZ by design

STORAGE:
├── S3: 11 nines durability (cross-AZ by default)
├── EBS: single-AZ (use EFS for shared)
└── EFS: multi-AZ by default

RESULT: any single AZ failure → automatic, zero downtime.
```

---

## Your DR Architecture (Cross-Region)

```
PRIMARY (eu-west-1):                    DR (eu-west-2):
├── EKS: 10 pods, full traffic          ├── EKS: 2 pods, idle (warm)
├── Aurora: primary (writes)            ├── Aurora Global: read replica
├── ALB: active, serving                ├── ALB: active, health checks pass
├── ElastiCache: full cluster           ├── ElastiCache: small cluster
├── Route53: health check PASS          ├── Route53: standby record
└── 100% traffic                        └── 0% traffic (until failover)

FAILOVER PROCESS (RTO < 15 min):
├── Minute 0: Route53 health check FAILS on primary
├── Minute 1: Alert fires (PagerDuty)
├── Minute 2: On-call validates (not false positive)
├── Minute 3: Decision: "declare failover"
├── Minute 3-5:
│   ├── Aurora Global: promote DR to primary (< 1 min)
│   ├── Route53: failover record activates (DNS → DR ALB)
│   ├── EKS DR: scale up (2 → 10 pods)
│   └── ElastiCache: warm up (cache misses initially)
├── Minute 5-10: DNS propagation (TTL 60s)
├── Minute 10-15: traffic on DR, validated
└── RECOVERED.

FAILBACK (when primary recovers):
├── Don't rush. Validate primary stable.
├── Reverse replication: DR → Primary
├── Test primary thoroughly
├── Switch back during maintenance window
└── Takes hours/days - not urgent
```

---

## Route53 Failover (How DNS Switches)

```
SETUP:
├── Primary: app.company.com → ALB eu-west-1 (failover, primary)
│   Health check: every 30s, 3 failures = unhealthy
├── Secondary: app.company.com → ALB eu-west-2 (failover, secondary)
├── TTL: 60 seconds

WHEN PRIMARY FAILS:
├── Health check: 3 failures (30s × 3 = 90s detection)
├── Route53: stops returning primary IP
├── Route53: returns DR IP
├── Users: next DNS lookup gets DR (within 60s TTL)
├── Total: ~2-3 minutes detection + switch
└── Cached DNS: wait up to TTL (60s)

AUTOMATED VS MANUAL:
├── Automated: Route53 switches automatically
│   Pro: fastest. Con: false positives possible.
├── Manual: alert fires, human decides
│   Pro: no false positives. Con: slower (5-10 min)
└── YOUR APPROACH: semi-automated
    Route53 auto-switches DNS.
    Aurora promotion = manual (irreversible decision).
```

---

## Aurora Global Database

```
HOW IT WORKS:
├── Primary cluster: eu-west-1 (reads + writes)
├── Secondary cluster: eu-west-2 (reads only, replicated)
├── Replication lag: < 1 second (storage-level)
└── Up to 5 secondary regions

FAILOVER:
├── PLANNED (maintenance):
│   aws rds failover-global-cluster --global-cluster-identifier my-global
│     --target-db-cluster-identifier dr-cluster
│   ├── Zero data loss (waits for sync)
│   ├── 1-2 minutes
│   └── Reverses roles (old primary becomes secondary)
│
├── UNPLANNED (disaster):
│   aws rds failover-global-cluster --global-cluster-identifier my-global
│     --target-db-cluster-identifier dr-cluster --allow-data-loss
│   ├── May lose replication lag (< 1 second usually)
│   ├── < 1 minute
│   ├── Old primary DETACHED
│   └── "Break glass" option
```

---

## DR Testing

```
YOU MUST TEST DR. Untested DR = no DR.

QUARTERLY TEST:
├── Schedule: maintenance window (Sunday 2AM)
├── Notify: stakeholders, on-call
├── Execute:
│   ├── Simulate primary failure
│   ├── Validate: Route53 failover
│   ├── Validate: Aurora promotes
│   ├── Validate: EKS scales
│   ├── Validate: end-to-end (request → response → correct data)
│   └── Measure: actual RTO (stopwatch)
├── Failback: switch to primary, verify
├── Document: what worked, what was slow
├── Report: actual RTO vs target
└── Fix anything that was slow before next test

CHAOS ENGINEERING:
├── AWS Fault Injection Simulator (FIS)
├── Inject: AZ failure, pod kills, network partition
├── Start small: kill pod → kill AZ → kill service
├── Monthly (smaller scope than full DR test)
└── Proves auto-healing works
```

---

## Key AWS Services for HA/DR

```
| Service         | HA (Multi-AZ)            | DR (Cross-Region)             |
|-----------------|--------------------------|-------------------------------|
| Route53         | Health checks            | Failover routing to DR        |
| Aurora          | Auto-failover < 30s      | Global Database               |
| DynamoDB        | Built-in                 | Global Tables (active-active) |
| S3              | Built-in 11 nines        | Cross-Region Replication      |
| EKS/ECS         | Pods across AZs          | Separate cluster in DR        |
| ElastiCache     | Multi-AZ failover        | Global Datastore              |
| ALB             | Multi-AZ default         | Separate ALB in DR            |
| Secrets Manager | Regional                 | Replicate cross-region        |
| KMS             | Regional                 | Multi-region keys             |
| CloudFront      | Global                   | Origin failover               |
```

---

## Cost of DR

```
WARM STANDBY COST:
├── Aurora Global (secondary): ~$500/month
├── EKS DR (2 pods): ~$200/month
├── ALB in DR: ~$50/month
├── ElastiCache (small): ~$100/month
├── NAT Gateway: ~$100/month
├── S3 CRR: ~$30/month
├── Route53 health checks: ~$5/month
├── TOTAL: ~$1,000/month
├── PRIMARY: ~$5,000/month
└── DR = ~20% of primary

COST OF NOT HAVING DR:
├── Revenue app down 8 hours
├── Revenue loss: $X per hour
├── SLA breach: penalties
├── Customer trust: damaged
└── If hourly loss > $1K/month → DR pays for itself
```

---

## HA/DR Per Workload

```
| Workload            | HA?  | DR?  | Strategy        |
|---------------------|------|------|-----------------|
| Revenue APIs        | Yes  | Yes  | Warm Standby    |
| Customer database   | Yes  | Yes  | Aurora Global   |
| Internal tools      | Yes  | No   | Multi-AZ only   |
| Dev/Test            | No   | No   | Single-AZ OK    |
| CI/CD (Jenkins)     | Yes  | No   | Multi-AZ        |
| Monitoring          | Yes  | Yes  | Cross-region S3 |
| DNS (Route53)       | Built-in | Built-in | Global   |
```

---

## 5 Scenario Q&As

```
Q: "eu-west-1 goes down. Walk me through recovery."
A: "Route53 health check fails after 90 seconds. DNS auto-points to eu-west-2.
    Aurora Global: promote DR cluster (< 1 min). EKS: already running 2 pods,
    HPA scales to 10 within 3 min. ElastiCache: cold initially, warms in minutes.
    RTO: under 15 minutes. RPO: < 5 min (replication lag)."

Q: "How do you test DR?"
A: "Quarterly scheduled test during maintenance window. Simulate primary failure,
    execute runbook, measure actual RTO, validate data integrity, failback.
    Document results. Also monthly FIS chaos tests for smaller injections."

Q: "What's your RPO/RTO and why?"
A: "RPO < 5 min, RTO < 15 min. Business requirement: revenue-critical,
    $X/hour downtime cost. Warm standby gives this at 20% of primary cost.
    Active-active would give RTO ~0 but doubles cost - not justified."

Q: "AZ failure vs Region failure?"
A: "AZ: automatic. Multi-AZ everything. Aurora < 30s. Pods reschedule. Zero intervention.
    Region: semi-automated. Route53 auto-switches. Aurora promotion manual decision.
    EKS scales. 15 min total."

Q: "Data consistency during failover?"
A: "Aurora Global: < 1 second replication lag. On failover, lose at most that lag.
    For zero-loss: synchronous replication (impacts write latency).
    Business accepts < 5 min RPO for normal performance trade-off."
```

---

## Interview One-Liner

> "HA: Multi-AZ everything - Aurora auto-failover under 30 seconds, pods across 3 AZs with anti-affinity, ALB routes around unhealthy. DR: Warm Standby in second region - Aurora Global with sub-second replication, EKS at minimum capacity, Route53 failover routing. RPO under 5 minutes, RTO under 15. Tested quarterly. Costs 20% of primary - insurance against regional failure."
