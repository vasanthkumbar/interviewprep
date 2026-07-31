# GitOps for Infrastructure

## Principle

```
Git = single source of truth for ALL infrastructure
├── Every change goes through PR (reviewed, auditable)
├── Pipeline applies changes (not humans running CLI)
├── Git history = audit trail (who changed what, when, why)
├── Rollback = git revert (simple, tested)
└── No manual changes (console changes = drift = detected + reverted)
```

## Repo Structure

```
infra-repo/
├── modules/          (reusable Terraform modules)
│   ├── vpc/
│   ├── ecs-service/
│   └── rds/
├── accounts/         (per-account configuration)
│   ├── network-hub/
│   ├── payments-prod/
│   └── shared-services/
├── policies/         (SCPs, Config rules)
│   ├── scps/
│   └── config-rules/
├── pipelines/        (CI/CD definitions)
│   └── buildspec.yml
└── docs/             (architecture decisions)
    └── ADRs/
```

## Pipeline Flow

```
1. Engineer creates branch + makes change
2. PR opened → automated checks:
│   ├── terraform fmt (formatting)
│   ├── terraform validate (syntax)
│   ├── tflint (linting)
│   ├── checkov/tfsec (security scan)
│   └── terraform plan (preview what changes)
3. Plan output posted to PR as comment
4. Reviewer approves (after reading plan)
5. Merge → pipeline runs terraform apply
6. Post-apply: run integration tests
```

## Drift Detection

```
Scheduled (daily/weekly):
├── terraform plan (no changes expected)
├── If drift detected: alert team
├── Options:
│   ├── Auto-fix: terraform apply to revert drift (risky)
│   └── Alert: notify team to investigate (safer)
└── Most common drift: someone changed a security group in console
```

## Key Interview Points

1. "Git is truth. Pipeline applies. No human runs terraform apply manually."
2. "Plan output in PR: reviewer sees exactly what will change before approving."
3. "Security scanning (checkov/tfsec) in pipeline catches issues before deployment."
4. "Drift detection: scheduled plan reveals manual changes. Alert or auto-revert."
5. "Rollback = git revert the commit. Pipeline re-applies previous state."
