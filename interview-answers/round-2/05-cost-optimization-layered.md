# How Do You Optimize Cost Across the Platform?

## 5-Minute Interview Answer (Layered, Bullet Points)

**Opening:** "I think about cost at every layer. Biggest savings come from architecture decisions upfront, not right-sizing after the fact."

---

### Compute
- Dev/staging: shut down outside business hours → 65% saving
- Graviton: 20% cheaper + 20% better performance, no code change for containers
- Spot: CI/CD agents, batch, tests → 60-90% discount
- Savings Plans: 1-year compute plan for steady-state prod → 30% off
- Right-sizing: Compute Optimizer → m5.xlarge at 15% CPU → switch to m5.large → 50% saving per instance

### Kubernetes
- Karpenter: picks cheapest instance type that fits, consolidates during low traffic
- Mixed instance types: don't lock into one family
- Requests/limits tuned: over-requested CPU = wasted reserved capacity

### Network (Silent Cost Killer)
- Cross-AZ traffic: $0.01/GB each way. Chatty services = adds up fast
- NAT Gateway: $0.045/GB. Pods pulling ECR images through NAT = pure waste
- VPC endpoints: S3 gateway = FREE. ECR/CloudWatch/STS endpoints = fixed hourly, eliminate NAT per-GB
- CloudFront: cheaper than direct data transfer ($0.085 vs $0.09/GB) + reduces origin fetches

### Storage
- S3 lifecycle: 30 days → IA (40% cheaper), 90 days → Glacier (80% cheaper)
- EBS: gp3 is 20% cheaper than gp2 AND better performance. Upgrade all. No downtime.
- Delete unattached EBS volumes (orphaned across 300 accounts)
- Snapshots: 30-day retention. Delete older unless compliance requires

### Database
- Dev/test: Aurora Serverless v2 (scales to near-zero). Not a full r5.xlarge for 10 queries/day
- Production: Reserved Instances for 24/7 databases → 30-40% off
- Read replicas: only if actually needed. Each costs same as primary. Don't add "just in case"
- DynamoDB: on-demand for new/unpredictable → provisioned with auto-scaling once stable (70% cheaper)

### Observability (Gets Expensive Fast)
- Logs: $0.50/GB ingested. Verbose DEBUG logging costs more than compute. Log INFO only in prod.
- Log retention: 30 days most, 7 days for debug. Not "forever"
- Metrics: high-res (1s) = 3x cost. Use only for critical alarms. Standard (60s) for everything else.
- Traces: sample 5-10% in prod. Not 100%. Temporarily increase for debugging only.

### AI/Bedrock (New Cost Centre)
- Model selection: Haiku for simple tasks (10x cheaper than Sonnet). Match model to complexity.
- maxTokens: always set explicitly. Without it = wastes tokens on verbose responses.
- Prompt caching: repeated system prompts → cache → 90% saving on input tokens
- Per-team budgets: warn at 80%, throttle at 100%. Prevent one team burning entire org budget.

### Governance (Making Savings Stick)
- Tagging: team + environment + project on every resource. SCP enforces. Can't attribute = can't optimize.
- Budgets: per-account, per-team. Alert at 80% forecast. Cost anomaly detection for spikes.
- Monthly review: show teams their spend. People optimize when they SEE cost.
- Golden path: platform team's Terraform modules have cost-optimized defaults baked in.

---

## AWS Cost Tools

### Services
- **Trusted Advisor**: flags idle resources (unused ELBs, low-utilization EC2, unattached EIPs, idle RDS). Free checks for all. Full checks with Business/Enterprise support.
- **Cost Explorer**: visualize spend by service/account/tag/time. Month-over-month comparison. Forecast future spend.
- **Cost Anomaly Detection**: ML-based, alerts when spend spikes unexpectedly. Per-service or per-account monitors.
- **Compute Optimizer**: recommends right-sized EC2, Lambda memory, EBS volume type, ASG config. Based on actual utilization.
- **Cost Optimization Hub**: single pane aggregating ALL savings recommendations (right-sizing, RIs, Savings Plans, idle resources) across accounts.
- **CUR (Cost and Usage Report)**: line-item billing data → Athena → SQL queries. "Which team spent most on Bedrock last month?" Detailed attribution.
- **Budgets**: set threshold per account/team/service. Alert at forecast 80%, actual 100%. Can auto-terminate or restrict actions on breach.
- **Savings Plans Recommendations**: Cost Explorer recommends optimal commitment based on last 30/60 days usage.
- **S3 Storage Lens**: dashboard showing storage breakdown by class, bucket, account. Finds optimization opportunities.
- **Right Sizing Recommendations (Cost Explorer)**: built-in EC2 right-sizing suggestions alongside Compute Optimizer.

### How I Use Them Together
- **Cost Optimization Hub**: weekly scan for quick wins across all accounts (one dashboard)
- **Cost Explorer**: monthly review with team leads (attribution, trends, anomalies)
- **Trusted Advisor**: sweep for idle resources quarterly (unused ELBs, EIPs, volumes)
- **Compute Optimizer**: before any capacity change (right-size first, scale second)
- **CUR + Athena**: deep-dive when something doesn't add up (line-item forensics)
- **Budgets**: always on, per-team, auto-alert (prevent surprises)
- **Cost Anomaly Detection**: always on, auto-alert within hours of unusual spend

---

## Closing

"Architecture drives 80% of cost. Right-sizing is the remaining 20%. Big levers first - eliminate waste, match tier to usage, commitments for steady-state. Then continuous optimization for the tail."

---

## Follow-Up: "Give Me a Number"

> "$300K annual savings. Top 3: non-prod shutdown (65% off most accounts), VPC endpoints replacing NAT ($40K/year), Savings Plans (30% off committed compute). Zero application changes."

---

## Follow-Up: "How Do You Get Teams To Care?"

> "Show them the bill. Most devs have never seen their service's cost. Make cost visible (dashboards, monthly review), optimization easy (golden path with defaults), celebrate wins publicly. FinOps is culture, not just tooling."

---

## Follow-Up: "Savings Plans vs Reserved Instances?"

- **Savings Plans**: flexible (any instance type/family/region). Covers EC2 + Fargate + Lambda. Recommended for most.
- **Reserved Instances**: specific instance type in specific AZ. Slightly higher discount. Less flexible.
- **My approach**: Savings Plans for compute (flexibility). RIs only for RDS/ElastiCache (no Savings Plan equivalent for databases).
