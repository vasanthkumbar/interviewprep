# Topic 28: Cost Management

## Table of Contents
- [What It Is & Why It Matters](#what-it-is--why-it-matters)
- [Cost Management Stack](#the-cost-management-stack)
- [Cost Visibility](#1-cost-visibility)
- [Cost Governance](#2-cost-governance)
- [Cost Optimization](#3-cost-optimization)
- [Cost Attribution & Chargeback](#4-cost-attribution--chargeback)
- [Cost Anomaly Detection](#5-cost-anomaly-detection)
- [Enterprise Architecture](#6-enterprise-cost-governance-architecture)
- [Architecture Decisions](#architecture-decisions--trade-offs)
- [Interview-Ready Talking Points](#interview-ready-talking-points)
- [References](#references)

---

## What It Is & Why It Matters

At Principal Architect level, you're accountable for cost efficiency. Every architecture decision has a cost implication. Cost management at enterprise scale is:
- Tagging strategy enabling attribution
- Budgets with automated enforcement
- Reserved capacity vs on-demand decisions
- Cost-aware architecture patterns
- Chargeback models for shared services

---

## The Cost Management Stack

```
1. VISIBILITY (where is money going?)
   ├── Cost Explorer (service/account/tag breakdown)
   ├── CUR 2.0 (line-item data → Athena)
   └── Cost Allocation Tags

2. GOVERNANCE (prevent overspend)
   ├── AWS Budgets (alerts + auto-actions)
   ├── SCPs (restrict expensive resources)
   └── Quotas (service limits)

3. OPTIMIZATION (spend less)
   ├── Reserved Instances / Savings Plans
   ├── Spot for fault-tolerant workloads
   ├── Right-sizing (Compute Optimizer)
   └── Architecture patterns (serverless, caching, tiering)

4. ATTRIBUTION (who spent what?)
   ├── Account-per-app (native attribution)
   ├── Tags (CostCenter, Team, Project)
   └── Chargeback/showback models
```

---

## 1. Cost Visibility

### Cost Explorer

```bash
# Cost by service
aws ce get-cost-and-usage \
  --time-period Start=2026-07-01,End=2026-08-01 \
  --granularity MONTHLY --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE

# Cost by account
aws ce get-cost-and-usage \
  --time-period Start=2026-07-01,End=2026-08-01 \
  --granularity MONTHLY --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=LINKED_ACCOUNT
```

### Tagging Strategy

| Tag Key | Purpose | Enforced Via |
|---------|---------|--------------|
| CostCenter | Finance chargeback | SCP (deny create without) |
| Team | Team attribution | SCP |
| Environment | Env breakdown | Account name |
| Application | App-level cost | Tag policy |

**SCP enforcing tags:**
```json
{
  "Sid": "DenyUntagged",
  "Effect": "Deny",
  "Action": ["ec2:RunInstances", "rds:CreateDBInstance"],
  "Resource": "*",
  "Condition": { "Null": { "aws:RequestTag/CostCenter": "true" } }
}
```

### CUR 2.0 (Deep Analysis)

CUR → S3 → Athena for per-resource, hourly, line-item cost data.

```sql
-- Top 10 expensive resources
SELECT line_item_resource_id, SUM(line_item_unblended_cost) AS cost
FROM cur_table WHERE month = '7' AND year = '2026'
GROUP BY line_item_resource_id ORDER BY cost DESC LIMIT 10
```

---

## 2. Cost Governance

### Budgets (Enterprise Structure)

```
Org budget: $500K/month (CFO alert at 80%, 100%)
├── Production OU: $350K
├── Non-Prod OU: $50K
├── Sandbox OU: $10K
└── Per-account: payments-prod $80K, sandbox-* $500 each
```

Budget with auto-action:
```
80% → email team lead
100% → SNS → escalation
120% → Lambda → stop non-prod instances
```

### SCPs as Cost Guardrails

```json
// Block expensive instance types in non-prod
{
  "Sid": "DenyExpensiveInstances",
  "Effect": "Deny",
  "Action": "ec2:RunInstances",
  "Resource": "arn:aws:ec2:*:*:instance/*",
  "Condition": {
    "ForAnyValue:StringLike": {
      "ec2:InstanceType": ["p4*", "p5*", "x2*", "dl1*", "trn1*"]
    }
  }
}
```

---

## 3. Cost Optimization

### Reserved Instances vs Savings Plans

```
RI: locked to type + AZ, highest discount (~72%)
EC2 Instance SP: locked to family + region (~72%)
Compute SP: any instance/Fargate/Lambda, any region (~66%)

Decision:
├── Stable, known workload → RI
├── EC2-heavy, might resize → EC2 Instance SP
├── Mixed (EC2 + Fargate + Lambda) → Compute SP
└── Target: 70-80% coverage, 20-30% on-demand for burst
```

### Spot Instances

```
Use for: batch, CI/CD, analytics, ML training, ECS workers
Don't use for: databases, single-instance apps, stateful services

ASG mixed: 2 on-demand base + 70% spot above base
Strategy: price-capacity-optimized, multiple instance types
```

### Architecture-Level Optimization

| Pattern | Saves On |
|---------|---------|
| Serverless (Lambda) | Idle compute |
| Caching (CloudFront, ElastiCache) | DB + data transfer |
| S3 lifecycle → Glacier | Storage (90% cheaper) |
| VPC endpoint (gateway) | NAT data fees (S3/DynamoDB) |
| Graviton instances | 20% cheaper compute |
| Centralized NAT | Multiple NAT gateway costs |

---

## 4. Cost Attribution & Chargeback

### Three Models

```
Showback: "Team X, you spent $15K. FYI." (informational)
Chargeback: "$15K charged to your cost center." (financial)
Chargeback + allocation: "$15K direct + $2K shared infra." (complete)
```

### Handling Shared Costs

```
Transit Gateway → split by data transfer per account
Direct Connect → split by account count
Security tooling → split evenly
Logging → split by log volume
Platform team → allocated proportionally
```

### Attribution Pipeline

```
CUR 2.0 → S3 → Glue ETL → Athena → QuickSight dashboards
                   ├── Join with tag metadata
                   ├── Calculate shared allocations
                   └── Monthly report per team → Finance
```

---

## 5. Cost Anomaly Detection

```
Uses ML to learn spending patterns, alerts on deviations.

Real example: script launched 500 GPU instances at 3am.
Without detection: $384K bill before anyone notices.
With detection: alert in 10 minutes, stopped in 15.
```

---

## 6. Enterprise Cost Governance Architecture

```
Management Account:
├── Consolidated billing
├── Org-level budgets
├── Cost Anomaly Detection
├── RI/SP purchases (shared across org)
└── CUR 2.0 → Athena

SCPs (via OUs):
├── Enforce tagging
├── Block expensive instances (non-prod)
└── Block expensive services (sandbox)

Per Account:
├── Budget with auto-actions
└── Config rule: tag compliance

Reporting:
├── QuickSight dashboards
├── Monthly chargeback to finance
└── Quarterly optimization review
```

---

## Architecture Decisions & Trade-Offs

| Decision | Option A | Option B | Guidance |
|----------|----------|----------|----------|
| Attribution | Account-per-app | Tags in shared accounts | Account-per-app for prod. Tags for shared. |
| Commitment | Savings Plans | Reserved Instances | SP for flexibility, RI for ultra-stable |
| Budget enforcement | Alerts only | Auto-actions | Alerts for prod, auto-stop for sandbox |
| Shared costs | Even split | Proportional | Proportional fairer but harder |
| Tag enforcement | Tag policy (detect) | SCP (prevent) | SCP in prod, tag policy in dev |

---

## Interview-Ready Talking Points

1. "Account-per-app gives native cost attribution. Tags fill gaps for shared services."
2. "SCPs prevent cost surprises structurally. Can't launch p4d in sandbox."
3. "70-80% SP/RI coverage, 20-30% on-demand. Never 100% committed."
4. "Chargeback changes behavior. Teams optimize when they feel the cost."
5. "Cost Anomaly Detection is non-negotiable. Catches 3am runaway scripts."

---

## References

- [AWS Cost Management](https://docs.aws.amazon.com/cost-management/)
- [Savings Plans](https://docs.aws.amazon.com/savingsplans/latest/userguide/what-is-savings-plans.html)
- [Compute Optimizer](https://docs.aws.amazon.com/compute-optimizer/latest/ug/what-is-compute-optimizer.html)
- [CUR 2.0 + Athena](https://docs.aws.amazon.com/cur/latest/userguide/cur-query-athena.html)
- [Cost Anomaly Detection](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-ad.html)
- [Well-Architected Cost Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html)
