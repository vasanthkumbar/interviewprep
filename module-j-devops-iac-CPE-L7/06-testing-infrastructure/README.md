# Testing Infrastructure

## Test Layers

```
Layer 1: Static Analysis (fastest, runs on every PR)
├── terraform fmt -check (formatting)
├── terraform validate (syntax)
├── tflint (linting, deprecated features)
├── checkov / tfsec (security policy checks)
└── cfn-lint (CloudFormation syntax + best practices)

Layer 2: Plan Analysis (runs on PR, before merge)
├── terraform plan (catches: resource replacement, deletion, errors)
├── OPA/Conftest (policy checks on plan output)
├── Cost estimation (infracost: what will this cost?)
└── Manual review (human reads the plan)

Layer 3: Integration Tests (runs after apply to non-prod)
├── Terratest (Go-based): apply, verify, destroy
├── Kitchen-Terraform: test infrastructure behavior
├── Custom scripts: curl endpoints, check connectivity
└── Smoke tests: basic "is it working?" validation

Layer 4: Compliance Checks (continuous, post-deploy)
├── AWS Config rules (is it still compliant?)
├── cfn-guard (CloudFormation compliance)
├── Sentinel (Terraform Enterprise policy-as-code)
└── Drift detection (has anything changed from Git state?)
```

## Key Interview Points

1. "Shift-left: catch issues in PR (static analysis + plan review), not in production."
2. "Every PR: fmt, validate, lint, security scan, plan. Block merge if any fail."
3. "Terratest for integration: actually deploy to test account, verify, tear down."
4. "Post-deploy: Config rules continuously validate. Drift detection catches manual changes."
5. "Cost estimation in PR (infracost): developer sees cost impact before merging."
