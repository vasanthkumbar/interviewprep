# Topic 27: Multi-Region Architecture

## Table of Contents
- [What It Is & Why It Matters](#what-it-is--why-it-matters)
- [Four DR Strategies (RPO/RTO)](#the-four-dr-strategies-rporto)
- [Data Replication Strategies](#data-replication-strategies)
- [Networking in Multi-Region](#networking-in-multi-region)
- [DNS & Traffic Routing](#dns--traffic-routing-route53)
- [Multi-Region Architecture Patterns](#multi-region-architecture-patterns)
- [Multi-Region in Multi-Account Organization](#multi-region-in-a-multi-account-organization)
- [Stateless vs Stateful](#stateless-vs-stateful-components)
- [Failover Automation](#failover-automation)
- [Cost Considerations](#cost-considerations)
- [Architecture Decisions](#architecture-decisions--trade-offs)
- [Interview-Ready Talking Points](#interview-ready-talking-points)
- [References](#references)

---

## What It Is & Why It Matters

Multi-region = running infrastructure in more than one AWS region for:
- **Disaster recovery** - region goes down, business continues
- **Low latency** - serve users from nearest region
- **Data residency** - EU data stays in EU (legal requirement)
- **Compliance** - some regulations mandate geographic separation

The decision is always: **cost of downtime vs cost of redundancy.**

---

## The Four DR Strategies (RPO/RTO)

```
RPO = How much DATA can you lose?
RTO = How long can you be DOWN?

Cost & Complexity ──────────────────────────────────────→ HIGH

┌────────────┐  ┌────────────┐  ┌─────────────┐  ┌──────────────┐
│  Backup &  │  │  Pilot     │  │  Warm       │  │  Active-     │
│  Restore   │  │  Light     │  │  Standby    │  │  Active      │
│            │  │            │  │             │  │              │
│ RPO: hours │  │ RPO: min   │  │ RPO: seconds│  │ RPO: ~zero   │
│ RTO: hours │  │ RTO: 10min │  │ RTO: minutes│  │ RTO: ~zero   │
│ Cost: $    │  │ Cost: $$   │  │ Cost: $$$   │  │ Cost: $$$$   │
└────────────┘  └────────────┘  └─────────────┘  └──────────────┘
```

### Backup & Restore
- DR region: nothing running, just backups stored (S3, snapshots)
- Disaster: launch from IaC, restore from backup
- RTO: 1-4 hours | Use for: non-critical, dev/test

### Pilot Light
- DR region: only data layer running (DB replica, DynamoDB Global Table)
- Compute: not running, but AMIs ready, IaC ready
- Disaster: scale up compute, promote DB, update DNS
- RTO: 10-30 min | Use for: business-critical, cost-balanced

### Warm Standby
- DR region: running at reduced scale, may handle some read traffic
- Disaster: scale up, promote DB, Route53 auto-failover
- RTO: 5-10 min | Use for: critical production

### Active-Active
- Both regions full capacity, serving traffic simultaneously
- Disaster: surviving region absorbs all traffic automatically
- RTO: ~0 (automatic) | Use for: payments, trading - where downtime = $/sec

---

## Data Replication Strategies

| Database | Multi-Region Option | Replication | RPO |
|----------|-------------------|-------------|-----|
| DynamoDB | Global Tables | Active-active, < 1 sec | ~0 |
| Aurora | Global Database | 1 writer + read replicas, < 1 sec | < 1 sec |
| RDS (non-Aurora) | Cross-Region Read Replica | Async, seconds-minutes | seconds-min |
| ElastiCache Redis | Global Datastore | Active-passive, < 1 sec | < 1 sec |
| S3 | Cross-Region Replication | Async, minutes | minutes |
| EBS | Snapshot copy | Point-in-time | hours |

### DynamoDB Global Tables (Active-Active)
```
us-east-1 DynamoDB ◄──── auto-replicate (<1 sec) ────► us-west-2 DynamoDB
(read + write)                                          (read + write)
```
Both regions write. Conflicts: "last writer wins" (timestamp).

### Aurora Global Database (Active-Passive Write)
```
us-east-1 Aurora Primary ─── async <1 sec ───► us-west-2 Aurora Secondary
(read + write)                                  (read only)

Failover: promote secondary (~1 minute)
```
Only ONE writer at a time. Not true active-active for writes.

---

## Networking in Multi-Region

### Transit Gateway Peering
```
us-east-1                              us-west-2
┌──────────────────┐                  ┌──────────────────┐
│ TGW (hub east)   │◄── TGW Peering──►│ TGW (hub west)   │
└────────┬─────────┘   (encrypted,    └────────┬─────────┘
         │              AWS backbone)           │
   ┌─────┼─────┐                         ┌────┼─────┐
   ▼     ▼     ▼                         ▼    ▼     ▼
VPC-A  VPC-B  VPC-C                   VPC-D  VPC-E  VPC-F
```
- Inter-region, encrypted, AWS backbone (never internet)
- Data transfer: $0.02/GB cross-region

### On-Prem Connectivity Options
```
Option A: Direct Connect to BOTH regions (best, expensive: 2x DX)
Option B: DX to primary + TGW peering (problem: primary down = no path)
Option C: DX to primary + VPN to DR (balanced: VPN backup ~30 sec failover)
```

---

## DNS & Traffic Routing (Route53)

| Policy | How It Works | Use Case |
|--------|-------------|----------|
| Failover | Primary/secondary, secondary if health check fails | Active-passive DR |
| Weighted | Split by percentage (90/10) | Canary, warm standby |
| Latency | Route to lowest-latency region | Active-active |
| Geolocation | Route by user's country/continent | Data residency (GDPR) |

### Global Accelerator vs Route53 Failover

```
Route53 Failover:
├── DNS-based: client must re-resolve
├── TTL delay: 60 seconds minimum before clients see change
└── Good for: most use cases

Global Accelerator:
├── Anycast IPs: no DNS resolution needed
├── Failover: < 30 seconds (no TTL issue)
└── Good for: sub-minute RTO requirements (payments, trading)
```

---

## Multi-Region Architecture Patterns

### Active-Passive
```
Route53 (Failover)
     │
     ├──► us-east-1 (PRIMARY): ALB → App → Aurora (writer)
     │                                         │ replicate
     └──► us-west-2 (DR, only if primary fails): ALB → App → Aurora (reader→promote)
```

### Active-Active
```
Route53 (Latency-Based)
     │
     ├──► us-east-1: ALB → App → DynamoDB Global Table
     │                              ▲
     │                              │ bi-directional replication
     │                              ▼
     └──► us-west-2: ALB → App → DynamoDB Global Table
```

### Follow-the-Sun (Data Residency)
```
Route53 (Geolocation)
     │
     ├── Europe → eu-west-1 (EU data, never leaves EU)
     ├── Americas → us-east-1 (US data)
     └── Asia → ap-southeast-1 (APAC data)

No cross-region replication of user data. Each region is independent.
```

---

## Multi-Region in a Multi-Account Organization

### OUs Are GLOBAL. Resources Are REGIONAL.

```
Organization (GLOBAL):
├── OUs, SCPs → apply everywhere
├── IAM roles → work in all regions
├── One account → can have resources in multiple regions

Regional:
├── VPCs, TGW, subnets
├── EC2, ECS, RDS, ALB
└── Must create per region
```

### Account Strategy for Multi-Region

**Same account, multiple regions (common):**
```
Account: payments-prod
├── us-east-1: primary stack
└── us-west-2: DR stack
```

**Separate accounts per region (data residency):**
```
Account: payments-us-prod (SCP: only us-east-1, us-west-2)
Account: payments-eu-prod (SCP: only eu-west-1, eu-central-1)
```
SCPs physically prevent EU data from existing in US regions.

### Network Hub Per Region
```
Account: network-hub
├── us-east-1: TGW-East, IPAM pool 10.1.0.0/16, DX
├── us-west-2: TGW-West, IPAM pool 10.2.0.0/16, VPN backup
├── eu-west-1: TGW-EU, IPAM pool 10.3.0.0/16, DX
└── TGW Peering: East ↔ West, East ↔ EU
```

---

## Stateless vs Stateful Components

```
EASY to replicate (stateless):        HARD to replicate (stateful):
├── Web/API servers                    ├── Databases
├── Containers (ECS/EKS)              ├── Caches (cold in DR)
├── Lambda                             ├── Message queues (in-flight messages)
├── Load balancers                     ├── File storage
└── CDN (CloudFront - global)          └── User sessions
```

**Rule:** Push state to managed services that handle replication (DynamoDB Global Tables, Aurora Global, ElastiCache Global Datastore). Make your application stateless.

---

## Failover Automation

### Route53 Health Check
```
Health check: /health on primary ALB
├── Interval: 10 seconds
├── Failure threshold: 3 consecutive
├── If fails → Route53 routes to secondary (within 60 sec TTL)
```

### Automated Runbook (Step Functions)
```
Trigger: health check alarm → SNS → Step Functions

Step 1: Verify failure (not a blip)
Step 2: Promote DR database
Step 3: Scale compute in DR
Step 4: Verify DR is serving
Step 5: Notify (PagerDuty + Slack)
```

---

## Cost Considerations

| Component | Cost Impact |
|-----------|------------|
| Compute | 2x (active-active) or 1.1x (pilot light) |
| Database (Aurora Global) | ~2x |
| Data transfer (cross-region) | $0.02/GB |
| S3 CRR | 2x storage + transfer |
| TGW peering | $0.02/GB |
| Load balancers | 2x |

**Optimization:**
- Pilot light: only data layer in DR (cheapest multi-region)
- RI/SP in primary only, on-demand in DR
- S3 Intelligent Tiering in DR

---

## Architecture Decisions & Trade-Offs

| Decision | Option A | Option B | Guidance |
|----------|----------|----------|----------|
| DR strategy | Pilot light | Active-active | Pilot light for most. Active-active only if RTO ~0 required. |
| Database | Aurora Global | DynamoDB Global | Aurora for relational. DynamoDB for active-active writes. |
| Routing | Route53 failover | Global Accelerator | Route53 for most. GA if < 30 sec failover needed. |
| Data residency | Geolocation routing | Separate accounts | Separate accounts + region-locking SCPs for strict compliance. |
| Failover trigger | Manual | Automated | Automate DNS. Keep DB promotion semi-automated. |
| Session state | Sticky sessions | External store (Redis) | Always external store. Sticky breaks on failover. |

---

## Interview-Ready Talking Points

1. "I choose DR strategy based on RPO/RTO and cost. Pilot light for most apps. Active-active only for payment-critical paths."

2. "Data replication is the hardest part. DynamoDB Global Tables for active-active writes. Aurora Global for relational with < 1 sec RPO."

3. "Route53 health checks give ~60 sec failover. For instant failover, Global Accelerator with anycast IPs eliminates DNS TTL delays."

4. "OUs are global, resources are regional. I enforce data residency with separate accounts + region-locking SCPs - not just routing."

5. "Pre-build the network in DR (VPCs, TGW, subnets). It's nearly free. On failover, you launch compute INTO existing infrastructure."

---

## References

- [AWS Disaster Recovery Whitepaper](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-workloads-on-aws.html)
- [Route53 DNS Failover](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover.html)
- [Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html)
- [DynamoDB Global Tables](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GlobalTables.html)
- [Transit Gateway Inter-Region Peering](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-peering.html)
- [Global Accelerator](https://docs.aws.amazon.com/global-accelerator/latest/dg/what-is-global-accelerator.html)
- [Well-Architected Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/plan-for-disaster-recovery-dr.html)
