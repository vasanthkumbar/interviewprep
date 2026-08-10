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
