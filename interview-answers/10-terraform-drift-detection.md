# Question: "How do you prevent infrastructure drift?"

**Also answers:**
- "How do you ensure code matches reality?"
- "How do you handle manual changes in production?"
- "How do you make Terraform safe for teams?"

---

## QUICK RECAP

```
├── Problem: manual console changes → code ≠ reality → apply is scary
├── Built: weekly terraform plan (detect), report (notify), action (fix/codify)
├── Critical resources: real-time detection via Config + Lambda auto-revert
├── Result: 95% zero-drift weeks, apply is safe, teams trust code
└── Principle: "code is source of truth. Drift is a bug, not a feature."
```

---

## 3-MINUTE ANSWER

> "After codifying everything in Terraform, I had a new problem: people still made manual changes. Old habits. Someone tweaks a security group in console for a 'quick fix', forgets to update code. Reality and code out of sync. Next apply: unexpected diff nobody understands.
>
> I built automated drift detection. Scheduled pipeline runs `terraform plan` against every production environment weekly. No apply - just plan. Zero changes = clean. Changes found = DRIFT. Report generated: exactly what drifted, which account, who owns it. Sent to the owning team.
>
> **Three outcomes per finding.** One: mistake - revert to code (`terraform apply`). Two: intentional but not codified - update code to match reality. Three: security violation - auto-remediate immediately via Config rule + Lambda, flag as policy violation.
>
> **Critical resources don't wait for weekly.** Security groups on production DBs, SCPs, IAM policies: Config rules detect in real-time. Change happens → detected in minutes → Lambda auto-reverts → notification sent. Continuous.
>
> **What this solved.** Before: drift accumulated silently for months. Apply was terrifying - 50 unexpected changes. People stopped running apply. Now: caught weekly (or immediately for critical). Apply is always clean. Small diffs. Safe.
>
> **Result:** 95% of weeks: zero drift. 5% that drifts: caught same day, resolved. No 'apply anxiety.' Teams trust the code because code matches reality."

---

## FOLLOW-UP Q&A

```
"What if someone needs an urgent manual change?"
→ "Do it. Fix the fire. But: next day, codify it in Terraform. The weekly 
   scan will catch it anyway. The rule: manual is acceptable for emergencies, 
   but it must be codified within 24 hours."

"How do you handle the auto-remediation false positives?"
→ "Auto-revert only for CLEAR policy violations: SG opened to 0.0.0.0/0, 
   encryption disabled. Not for: instance type changes or scaling adjustments. 
   Those go to the report for human review."
```

---

## EVOLUTION: Added driftctl (AI-Built CLI Tool)

> "I took the drift detection further. The weekly `terraform plan` approach works but has limitations: it requires full Terraform config, provider initialisation, and takes time across 300 accounts. I built a lightweight CLI tool - driftctl - using Go.
>
> **How it's different from terraform plan:**
> - `terraform plan`: needs full Terraform code + init + providers. Heavy. Slow at scale.
> - `driftctl`: only needs the STATE FILE + AWS credentials. Lightweight. Seconds not minutes.
>
> **Architecture:**
> - State Reader: parses .tfstate, extracts resource metadata into normalised struct
> - Cloud Fetcher: calls AWS APIs, gets actual resource state into same struct format
> - Drift Engine: compares both structs field by field, generates diff report
>
> **What it detects:**
> - Missing in cloud (resource in state but deleted from AWS - CRITICAL)
> - Extra in cloud (resource exists in AWS but not in state - unmanaged)
> - Modified attributes (someone changed config manually)
> - Tag changes (trivial but important for compliance/cost tracking)
>
> **How I use it:**
> - Cron job: runs every 60 minutes against all production accounts
> - Output: JSON report + Slack notification if drift found
> - Severity: missing resource = CRITICAL alert. Tag change = INFO.
> - On-call: critical drift pages the team. Minor drift goes to daily report.
>
> **Why Go:** fast execution (2-3 seconds per account scan), single binary (no runtime dependencies), easy to deploy as Lambda or container.
>
> **Result:** catches drift within 60 minutes of it happening. Before: weekly plan meant drift lived for up to 7 days. Now: maximum 1 hour. For critical resources (SGs, IAM): still real-time via Config rules. driftctl covers everything else comprehensively."

---

## UPDATED STRUCTURE

```
DRIFT DETECTION: TWO APPROACHES COMBINED

LAYER 1: driftctl (comprehensive, all resources)
├── Runs: every 60 minutes via cron
├── Compares: state file vs actual AWS (all resource types)
├── Detects: missing, extra, modified, tag changes
├── Speed: 2-3 seconds per account
├── Output: JSON report + Slack + PagerDuty for critical
└── Covers: everything Terraform manages

LAYER 2: AWS Config (real-time, critical resources only)
├── Runs: continuously (event-driven, immediate)
├── Detects: SG changes, encryption disabled, logging removed
├── Response: auto-remediate via Lambda (revert in minutes)
├── Scope: only critical/security resources (not everything)
└── Covers: security-sensitive subset

TOGETHER:
├── Config: catches critical violations in MINUTES (real-time)
├── driftctl: catches ALL drift within 60 MINUTES (comprehensive)
├── Weekly plan: still runs as validation (belt and suspenders)
└── Nothing drifts undetected for more than 1 hour
```

---

## FOLLOW-UP: "How did you build driftctl?"

```
→ "Built in Go. Three components: state reader parses .tfstate JSON, 
   cloud fetcher calls AWS APIs (describe-instances, describe-buckets, etc.), 
   drift engine compares normalised structs and generates a diff report. 
   Used Kiro to accelerate development - it generated the AWS provider 
   scaffolding and the comparison logic. I designed the architecture, 
   reviewed and tested the output. Deployed as a container on ECS, 
   scheduled via EventBridge every 60 minutes. Took about 2 weeks 
   from concept to production."
```
