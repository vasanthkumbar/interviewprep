# Toil Reduction

## What Is Toil

```
Toil = manual, repetitive, automatable work that grows with system size
     and has no lasting value.

IS toil:
├── Manually restarting failed services
├── Manually provisioning accounts/resources
├── Copy-pasting configs between environments
├── Manually investigating every alert
└── Repeating the same runbook steps weekly

NOT toil:
├── Design work (creates lasting value)
├── Project work (one-time effort)
├── On-call that's investigating NEW problems
└── Automation work (eliminates future toil)
```

## Measuring Toil

```
Track: what % of engineer time is spent on toil?
Target: < 50% toil (Google SRE recommendation)
If > 50%: team is drowning, must prioritize automation

How to track:
├── Time logs (rough: tag tickets as "toil" vs "project")
├── Count of manual interventions per week
├── Repeat ticket analysis (same issue recurring)
└── Runbook execution count (each execution = toil)
```

## Automation Strategy

```
Priority (automate highest-impact first):
├── Most frequent toil (done daily/weekly)
├── Most time-consuming toil (takes hours each time)
├── Most error-prone toil (manual steps that often fail)
└── Most scaling-dependent (grows with system size)

Examples:
├── Manual account vending → AFT pipeline (one-time → automated forever)
├── Manual runbook steps → Step Functions / Lambda (auto-remediation)
├── Manual scaling → auto-scaling policies
├── Manual patching → Systems Manager Patch Manager
├── Manual cert rotation → ACM (auto-renews)
└── Manual incident page → CloudWatch auto-remediation actions
```

## Key Interview Points

1. "Toil = manual, repetitive, no lasting value, scales with system size. Target < 50% of time."
2. "Automate most-frequent first. Each automation permanently eliminates a class of toil."
3. "Self-healing systems: auto-remediation for known issues (CloudWatch → Lambda → fix)."
4. "If the same alert fires 3+ times: automate the response or fix the underlying issue."
5. "Every runbook that a human executes more than twice should become automation."
