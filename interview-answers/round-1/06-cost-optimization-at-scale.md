# Question: "Give me an example of cost optimization at scale"

**Also answers:**
- "How do you handle cloud spend?"
- "Tell me about saving the business money"
- "How do you influence commercial decisions?"
- "How do you prevent cost drift?"

---

## QUICK RECAP

```
├── Found: no governance, all on-demand, no visibility per team
├── 3 tools for 90% of savings: Cost Explorer + Compute Optimizer + Cost Optimization Hub
├── Actions: RI/SP, DynamoDB reserved, gp2→gp3, spot, scheduling, cleanup, license review
├── Governance: tagging SCP, delegated billing account, monthly Director reviews
├── Result: millions saved, 5% forecast accuracy, teams accountable
└── Theme: "Cost is an architecture concern, not a finance afterthought"
```

---

## 5-MINUTE ANSWER

> "I treat cost as an architecture concern - same rigour as security or reliability. When I assessed our environment, there was no cost governance. Everything on-demand, no visibility per team, no commitments, no right-sizing. I fixed it systematically.
>
> **Visibility first.** Enforced tagging via SCP - can't create resources without Team, Environment, CostCenter. Set up a delegated billing account with org-wide Cost Explorer, CUR piped to Athena for deep analysis. Monthly review with each Director: here's your team's spend, here's waste, here's trend.
>
> **Where to find savings (3 tools, 90% coverage).** Cost Explorer: shows WHERE money goes - top services, top accounts, on-demand vs reserved gaps. Compute Optimizer: shows WHAT is over-provisioned - actual CPU/memory over 14 days, recommends right-size. Cost Optimization Hub: aggregates ALL recommendations across all accounts into one prioritized list.
>
> **Actions taken.** EC2 Savings Plans for steady baseline (30% saving). RDS Reserved Instances for production databases (40%). DynamoDB prepaid capacity for predictable tables (50-70% cheaper than on-demand). Right-sized 30+ instances using Compute Optimizer data. Migrated 200+ EBS volumes gp2→gp3 (20% cheaper, better performance, zero risk). Non-prod scheduling: stop 7PM, start 8AM, weekends off (65% hours eliminated). Spot for Jenkins agents and batch (70% cheaper). Weekly orphan cleanup: idle EBS, unused EIPs, empty ALBs - first sweep cleared $15K/month.
>
> **License renegotiation.** $3M contract for 3 years signed without technical review. Restrictions: locked instance families, locked regions. Prevented optimization. I analysed usage vs entitlements, brought data to Director and procurement, renegotiated with vendor. Removed restrictions that were costing us hundreds of thousands in inability to right-size.
>
> **Prevent drift.** Terraform drift detection weekly. Budget alerts hourly per team. Infracost in CI/CD pipeline (engineers see cost impact before deploying). Quarterly FinOps review with finance.
>
> **Result:** millions saved annually. Forecast accuracy within 5%. Every team sees their cost. Cost per transaction trending down even as traffic grows."

---

## TOOLS & WHERE TO LOOK

```
| Tool                    | Where                              | What It Finds                    |
|-------------------------|------------------------------------|----------------------------------|
| Cost Explorer           | Billing account (delegated)        | WHERE money goes, trends, gaps   |
| Compute Optimizer       | Per account (org-wide view)        | Over-provisioned EC2/Lambda/EBS  |
| Cost Optimization Hub   | Billing console (org-wide)         | ALL recommendations, prioritized |
| Trusted Advisor         | Per account                        | Idle resources, coverage gaps    |
| CUR + Athena            | S3 in billing account              | Deep SQL analysis, custom slicing|
| AWS Budgets             | Billing account                    | Alerts per team/account          |
| Infracost               | CI/CD pipeline (PR level)          | Cost impact BEFORE deploying     |
| Kubecost                | EKS cluster                        | Per-pod/namespace cost           |
```

## ALL ACTIONS TABLE

```
| Action                     | Tool / Method                    | Saving          | Risk   |
|----------------------------|----------------------------------|-----------------|--------|
| EC2 Savings Plans          | 1yr compute SP                   | ~30%            | Low    |
| RDS Reserved Instances     | 1yr partial upfront              | ~40%            | Low    |
| DynamoDB reserved capacity | Prepaid WCU/RCU                  | ~50-70%         | Low    |
| Right-size instances       | Compute Optimizer                | ~30-50%         | Low    |
| EBS gp2 → gp3             | Modify in-place                  | ~20%            | Zero   |
| Non-prod scheduling        | Lambda + EventBridge             | ~65% of hours   | Zero   |
| Spot instances             | Jenkins agents, batch            | ~70%            | Medium |
| Orphan cleanup             | Weekly automated report          | $15K+/month     | Zero   |
| VPC endpoints (replace NAT)| S3 gateway (free)                | $200-500/month  | Zero   |
| Graviton instances         | m7g/c7g/r7g (ARM)                | ~20-30%         | Low    |
| S3 lifecycle              | IA → Glacier (old data)          | ~60-80% storage | Zero   |
| CloudWatch log retention   | Reduce ∞ → 90 days              | Significant     | Zero   |
| License renegotiation      | Usage analysis + vendor          | $hundreds of K  | Zero   |
| Tagging enforcement        | SCP                              | Enables tracking| Zero   |
| Terraform drift detection  | Weekly plan                      | Prevents drift  | Zero   |
```

## COST VISIBILITY SETUP (Multi-Account)

```
Management Account (don't login here)
├── Delegates billing to → Billing/FinOps Account
│   ├── Cost Explorer (org-wide view)
│   ├── Cost Optimization Hub (aggregated recommendations)
│   ├── Budgets (per team, per account, hourly alerts)
│   ├── CUR → S3 → Athena (SQL against full bill)
│   ├── QuickSight dashboards (for Directors/VPs)
│   └── Anomaly Detection (spike alerts)
├── Individual accounts: see own cost only
└── You access: billing account for all analysis
```

---

## FOLLOW-UP Q&A

```
"How do you decide reserved vs on-demand?"
→ "If it ran every hour for 3 months straight: reserve. Spiky/unpredictable: 
   on-demand. Never reserve more than minimum consistent baseline."

"Isn't right-sizing risky?"
→ "Never without data. Compute Optimizer shows 14 days actual utilisation. 
   If peak is 15% on m5.2xlarge, m5.large gives 100% headroom above peak. 
   Conservative. Scale up takes 5 minutes if needed."

"How do you handle the license conversation?"
→ "Bring data: actual usage vs contract terms. Show the gap. Work with 
   procurement and vendor collaboratively. Not adversarial - show we're 
   staying as customers but need terms that allow optimization."
```

---

## AUTOMATED COST OPTIMIZATION FRAMEWORK (What I Built)

### The Problem
```
├── 300 accounts. Nobody checks Cost Optimization Hub for each.
├── Savings rot: unattached volumes exist months, nobody notices.
├── No ownership: "whose resource?" → nobody claims → never deleted.
├── Quarterly surprise: "why $50K more?" → too late.
└── Without visibility → no action.
```

### Architecture
```
EventBridge (daily 6am) → Lambda (collect + process) → S3 (processed CSV)
Athena (table on S3) → QuickSight (dashboard) → team leads view
Same Lambda → SNS → Slack/email weekly summary
```

### How It Works
```
LAMBDA (daily):
├── Pulls: Cost Optimization Hub API (all recommendations org-wide)
├── Pulls: Compute Optimizer API (right-sizing recs)
├── Pulls: Cost Explorer API (spend by team/service)
├── Pulls: Trusted Advisor (idle resources)
├── Processes: normalize, rank by $ savings, group by team
├── Writes: processed CSV/JSON to S3
└── Sends: top 10 summary to SNS → Slack/email to team leads

DASHBOARD (QuickSight via Athena):
├── Total savings opportunity: $47K/month
├── Top 10 actions (ranked by $)
├── By team (each team sees their waste)
├── Trend (month-over-month: improving or degrading?)
├── Clickable: links to resource in AWS Console
└── Refreshes daily. Always current.

NOTIFICATIONS (push to teams):
├── Weekly Slack: "#cost-savings: Team X has $8K savings available"
├── Threshold: new opportunity > $5K → immediate alert
├── Monthly email: per-team summary to leads
└── People don't check dashboards. Push TO them.
```

### Automated Cleanup
```
├── Unattached EBS: flagged → Slack to team → auto-delete after 30 days unclaimed
├── Old AMIs: no launches in 90 days → notify → deregister after 14 days
├── Non-prod RDS: auto-stop outside hours (7pm-7am + weekends)
├── Idle ALBs/NLBs: zero targets for 7 days → flag → notify team
└── All automated. Runs weekly. No manual effort.
```

### Cost to Run This Framework
```
├── Lambda: ~$1-5/month
├── S3: pennies
├── Athena: pennies per query
├── QuickSight: $12-24/month per author (readers free)
├── EventBridge + SNS: free/pennies
├── TOTAL: ~$20-50/month
└── SAVES: $300K+/year. ROI = insane.
```

### Cross-Account Setup
```
├── Runs from: billing/FinOps account (or dedicated cost-ops account)
├── Cost Optimization Hub: already org-wide (single API call, all accounts)
├── Compute Optimizer: per-account (cross-account read-only role)
├── IAM: Lambda assumes read-only role in each account
└── One place. All accounts. One dashboard.
```

### Build Time
```
├── Day 1: Lambda + IAM + test API calls
├── Day 2: Processing logic + S3 output + Athena table
├── Day 3: QuickSight dashboard + SNS notifications
├── Day 4: Test end-to-end, fix edge cases
├── Day 5: Deploy (Terraform), document
└── ONE WEEK. One engineer. Runs forever.
```

### Result
```
├── $300K+ annual savings identified and actioned
├── 400+ orphaned resources cleaned
├── Non-prod DB cost reduced 60% (auto-stop)
├── Savings Plan coverage: 0% → 75%
├── Framework permanent: catches NEW waste automatically
├── Teams self-manage: they SEE cost → they act
└── Not a one-time cleanup. Permanent operating model.
```

### Interview One-Liner
> "I built an automated cost framework: Lambda daily pulls from Cost Optimization Hub, Compute Optimizer, Cost Explorer. Ranks by savings, groups by team. QuickSight dashboard + weekly Slack push. Auto-cleanup for orphans. $300K saved. Runs for $30/month. The system catches waste continuously - not a one-time exercise."
