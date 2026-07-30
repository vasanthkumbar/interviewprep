# Cost Management - Quick Revision

> Last-minute refresher. Read this 10 minutes before the interview.

## One-Liner

Cost management = visibility (where money goes) + governance (prevent overspend) + optimization (spend less) + attribution (who spent what).

## Must-Remember

- Account-per-app = native cost attribution (bill per account = app cost)
- Tags: CostCenter + Team enforced via SCP (deny create without tag)
- Budgets: per-org, per-OU, per-account (layered)
- SCPs block expensive resources (instance types, services) in non-prod
- 70-80% RI/SP coverage target, never 100% (need flexibility)
- Cost Anomaly Detection uses ML, catches runaway spend in minutes
- CUR 2.0 → S3 → Athena for deep per-resource analysis

## Commitment Cheat Sheet

| Type | Flexibility | Discount | Use When |
|------|-------------|----------|----------|
| Reserved Instance | Lowest (type+AZ) | ~72% | Ultra-stable workload |
| EC2 Instance SP | Medium (family+region) | ~72% | EC2-heavy, might resize |
| Compute SP | Highest (anything) | ~66% | Mixed: EC2+Fargate+Lambda |

## Quick Wins

- VPC gateway endpoint for S3/DynamoDB → avoids NAT data fees
- Graviton → 20% cheaper, 40% better perf
- S3 lifecycle → Glacier after 90 days (90% cheaper)
- Spot for batch/CI/CD (70-90% discount)
- Right-size with Compute Optimizer

## Chargeback Model

```
Direct costs → charged to team's account
Shared costs (TGW, logging, DX) → allocated proportionally
Monthly report → finance charges cost centers
```

## Key Talking Points

1. "Design for attribution from day one"
2. "SCPs prevent structurally, budgets detect financially"
3. "Chargeback changes behavior - teams optimize themselves"
4. "Anomaly detection catches what humans miss at 3am"
5. "Never 100% committed - 70-80% coverage leaves room for change"
