# Control Tower & Landing Zones - Quick Revision

> Last-minute refresher. Read this 10 minutes before the interview.

## One-Liner
Control Tower = managed service that sets up and governs a multi-account landing zone (logging, SSO, guardrails, account factory).

## Must-Remember Facts
- CT creates: Log Archive + Audit accounts, Security OU, Sandbox OU, org CloudTrail, Config everywhere, SSO
- Guardrail types: Preventive (SCP), Detective (Config Rule), Proactive (CFN Hook)
- Guardrail categories: Mandatory (can't disable), Strongly Recommended, Elective
- Log Archive: immutable, even root of that account can't delete (SCP protects it)
- Audit Account: delegated admin for SecurityHub/GuardDuty/Config, cross-account read-only
- Account Factory: Service Catalog (GUI) or AFT (Terraform/Git pipeline)
- AFT repos: account-request, global-customizations, account-customizations, provisioning-customizations
- CT is single-region (runs in home region only)
- Can enroll existing accounts into CT
- Lifecycle events fire to EventBridge on account creation
- Drift: CT detects manual changes to its managed resources

## Customization Layers
```
Layer 1: Control Tower (base governance)
Layer 2: CfCT/AFT (networking, extra SCPs, tooling)
Layer 3: Teams deploy their apps
```

## CfCT vs AFT
| | CfCT | AFT |
|---|---|---|
| Language | CloudFormation | Terraform |
| Trigger | CT lifecycle events | Git push |
| Best for | Org-wide policies | Per-account baselines |

## Architecture Pattern
```
Management (CT home, billing)
├── Security OU
│   ├── Log Archive (immutable logs)
│   └── Audit (security operations)
├── Infrastructure OU (Network Hub, Shared Services)
├── Workloads OU (Prod, Non-Prod)
└── Sandbox OU
```

## Key Talking Points
1. "CT provides the governed foundation - logging, SSO, guardrails. I customize on top with AFT for networking and compliance."
2. "Log Archive creates separation of duties - workload teams can't tamper with audit trails."
3. "Progressive compliance for acquisitions - enroll in relaxed OU first, tighten over weeks."
4. "Lifecycle events trigger account automation - no manual steps after account vending."
5. "Guardrails layer: mandatory protects CT itself, strongly recommended covers security basics, elective per-OU."

## Common Gotchas
- CT guardrails are a starting point - add custom SCPs alongside (they don't conflict)
- CT outage doesn't break existing guardrails (SCPs are in Organizations, not CT)
- Account Factory via Service Catalog is GUI-only and limited - use AFT for enterprise scale
- CT is single-region; use StackSets/AFT for multi-region baselines
- Don't modify CT-managed resources manually (triggers drift, hard to repair)
