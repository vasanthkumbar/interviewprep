# AWS Organizations - Quick Revision

> Last-minute refresher. Read this 10 minutes before the interview.

---

## One-Liner

AWS Organizations = manage hundreds of accounts as one unit with centralized billing and policy guardrails (SCPs).

---

## Must-Remember Facts

- Management account: billing only, NEVER run workloads, SCPs don't apply to it
- SCPs: set maximum permissions boundary - IAM cannot exceed what SCP allows
- SCP formula: `Effective Permission = IAM Policy ∩ SCP`
- SCPs take effect IMMEDIATELY (no delay)
- Max 5 SCPs per OU, max 5,120 chars per policy
- SCPs don't affect service-linked roles
- OUs nest up to 5 levels (keep it shallow - 2-3 recommended)
- Consolidated billing: volume discounts + RI/SP sharing across accounts
- Delegated administrator: run Security Hub, GuardDuty from Security account (not management)

---

## SCP Cheat Sheet

| Pattern | Use |
|---------|-----|
| Region restriction | `NotAction` + `StringNotEquals aws:RequestedRegion` |
| Protect security tools | Deny `guardduty:Delete*`, `config:Stop*`, `cloudtrail:Stop*` |
| Enforce tagging | Deny create actions with `Null: aws:RequestTag/Key: true` |
| Restrict instance types | Deny `ec2:RunInstances` with `StringNotLike ec2:InstanceType` |
| Prevent leaving org | Deny `organizations:LeaveOrganization` |
| Break-glass escape | `StringNotLike aws:PrincipalARN: *BreakGlassRole` condition |

---

## Architecture Pattern

```
Management (billing)
├── Security OU (Log Archive, Audit, Security Tooling)
├── Infrastructure OU (Network Hub, Shared Services)
├── Workloads OU
│   ├── Prod OU (strict SCPs)
│   └── Non-Prod OU (moderate SCPs)
├── Sandbox OU (spend limits)
└── Suspended OU (decommissioned)
```

---

## Key Talking Points

1. "Account boundaries are security and blast-radius boundaries"
2. "SCPs are the ceiling IAM cannot break through"
3. "Management account is sacred - billing only"
4. "Everything via IaC - SCPs in Git, reviewed, pipelined"
5. "One account per app in prod for cost attribution and isolation"

---

## Common Gotchas

- SCP on root doesn't affect management account (only member accounts)
- `NotAction` needed for region SCPs (global services like IAM, Route53 are region-less)
- New accounts inherit SCPs from OU immediately on placement
- Can't move account directly between Organizations (leave → invite)
- SCP applies to root user of member accounts too (only management account root is exempt)
