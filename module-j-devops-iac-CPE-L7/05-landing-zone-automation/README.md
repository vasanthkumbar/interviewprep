# Landing Zone Automation

## Account Vending Options

| Tool | Interface | Language | Creates | Customizes |
|------|-----------|----------|---------|-----------|
| Service Catalog Account Factory | GUI | Forms | ✅ | Basic only |
| CfCT | Git + Pipeline | CloudFormation | ❌ | ✅ (StackSets) |
| AFT | Git + Pipeline | Terraform | ✅ | ✅ (full) |
| Custom pipeline | Custom | Any | ✅ | ✅ |

## AFT (Account Factory for Terraform)

```
4 repos:
├── aft-account-request: defines new accounts (one .tf per account)
├── aft-global-customizations: applied to ALL accounts
├── aft-account-customizations: per-account-type baselines
└── aft-account-provisioning-customizations: post-creation hooks (Lambda)

Flow:
Git push → CodePipeline → Step Functions → Create account → Apply customizations → Notify
Time: ~30 minutes, zero manual steps.
```

## Global Customizations (Every Account Gets)

```
├── S3 Block Public Access (account level)
├── Default EBS encryption
├── IAM password policy
├── SecurityAuditRole (for security team)
├── CloudTrail (org trail handles this)
├── GuardDuty member enrollment
├── Config recorder enabled
└── Budget alarm ($X/month per account type)
```

## Per-Account-Type Customizations

```
production-baseline:
├── VPC from IPAM (region-appropriate pool)
├── TGW attachment (correct route table)
├── VPC endpoints (S3, ECR, SSM, Logs)
├── DNS resolver rules (shared via RAM)
└── Stricter IAM boundary

nonprod-baseline:
├── Smaller VPC from IPAM
├── TGW attachment (non-prod route table)
├── NAT Gateway (internet for dev)
└── Relaxed budget ($500/month)

sandbox-baseline:
├── Simple VPC with internet
├── Hard budget ($200/month auto-stop)
├── No TGW (isolated)
└── Auto-terminate instances > 7 days
```

## Key Interview Points

1. "AFT for Terraform-first orgs. CfCT for CloudFormation orgs. Both achieve same outcome."
2. "4 AFT repos: account-request (creates), global (all accounts), per-type (baselines), provisioning (hooks)."
3. "Zero manual steps: PR merged → account exists with full baseline in 30 minutes."
4. "Different baselines per account type: prod gets strict controls, sandbox gets budget limits."
5. "Global customizations ensure security minimum everywhere (encryption, Block Public Access, audit roles)."
