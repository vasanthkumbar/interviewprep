# Terraform at Scale

## Enterprise Patterns

### State Management

```
NEVER local state for teams. Always remote.

Backend: S3 + DynamoDB (locking)
├── S3 bucket: terraform-state-{account-id}-{region}
├── DynamoDB table: terraform-locks (prevents concurrent writes)
├── Encryption: SSE-KMS (state contains secrets)
├── Versioning: enabled (rollback state if corrupted)
└── Separate state per: environment, account, or component

State structure:
├── Per-account: state/{account-id}/terraform.tfstate
├── Per-component: state/networking.tfstate, state/iam.tfstate
└── NEVER one giant state file (slow plans, blast radius)
```

### Module Strategy

```
Modules = reusable infrastructure components

Structure:
├── modules/          (shared, versioned)
│   ├── vpc/          (standard VPC template)
│   ├── ecs-service/  (ECS Fargate service + ALB)
│   ├── rds/          (RDS with encryption, multi-AZ)
│   └── security/     (baseline IAM, SGs, Config rules)
│
├── environments/     (per-environment config)
│   ├── dev/          (uses modules, small sizes)
│   ├── staging/      (uses modules, mirrors prod config)
│   └── prod/         (uses modules, full size)
│
└── accounts/         (per-account deployment)
    ├── networking-hub/
    ├── payments-prod/
    └── shared-services/

Version modules: use git tags or registry versions (never source from main)
```

### Workspaces vs Directories

```
Workspaces: same code, different state (dev/staging/prod)
├── terraform workspace new dev
├── Pro: less code duplication
├── Con: all envs share same code (can't test changes in dev without affecting prod structure)

Directories: separate directory per environment (recommended)
├── environments/dev/main.tf
├── environments/prod/main.tf
├── Pro: can change dev without touching prod
├── Con: some duplication (mitigated by shared modules)

Enterprise recommendation: Directories + shared modules
```

### Terragrunt (DRY at Scale)

```
Terragrunt wraps Terraform for:
├── DRY backend configuration (define once in root, inherit everywhere)
├── DRY provider configuration (generate provider blocks)
├── run-all: apply across multiple directories in parallel
├── Dependencies: define which components depend on which
└── Common for: large multi-account, multi-region deployments
```

## Key Interview Points

1. "Remote state in S3 + DynamoDB locking. Never local. Encrypted. Versioned."
2. "Separate state per account/component. One giant state = slow + huge blast radius."
3. "Modules versioned via git tags. Never source from main (breaking changes)."
4. "Directories per environment (not workspaces). Allows dev changes without prod risk."
5. "Terragrunt for large-scale: DRY config, run-all for parallel applies, dependency ordering."
