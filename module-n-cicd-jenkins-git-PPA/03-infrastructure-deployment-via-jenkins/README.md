# Infrastructure Deployment via Jenkins

## Pattern: Terraform + Jenkins

```
Bitbucket repo (infrastructure code)
    │
    ├── PR created → webhook → Jenkins
    │   └── Runs: validate + plan + post plan as PR comment
    │
    ├── PR merged to main → webhook → Jenkins
    │   └── Runs: plan → approval gate → apply
    │
    └── Result: infrastructure deployed/updated
```

## Credentials Management

```
NEVER: hardcode AWS keys in Jenkinsfile or environment
ALWAYS: use Jenkins credentials store or external vault

Options:
├── Jenkins Credentials Plugin: encrypted storage, injected as env vars
├── HashiCorp Vault: external secrets, Jenkins plugin fetches at runtime
├── AWS IAM Role: Jenkins agent runs on EC2 with instance profile
│   └── Best: no credentials stored anywhere, role assumed automatically
├── OIDC federation: Jenkins → STS AssumeRoleWithWebIdentity (no keys)
└── For cross-account: assume role chain (Jenkins role → target account role)
```

## Multi-Account Deployment

```
Jenkins pipeline for 50 accounts:

stage('Deploy to Dev') {
    steps {
        withAWS(role: 'arn:aws:iam::DEV_ACCOUNT:role/TerraformRole') {
            sh 'terraform apply -auto-approve'
        }
    }
}

stage('Deploy to Prod') {
    steps {
        input message: 'Deploy to production?'  // manual gate
        withAWS(role: 'arn:aws:iam::PROD_ACCOUNT:role/TerraformRole') {
            sh 'terraform apply tfplan'
        }
    }
}

Pattern: Jenkins assumes different roles per target account.
Each account has TerraformRole with trust policy allowing Jenkins.
```

## Key Interview Points

1. "Jenkins assumes IAM role per target account (no stored credentials)."
2. "Plan in PR, apply on merge. Manual approval for production."
3. "Post terraform plan output as PR comment (reviewer sees exact changes)."
4. "Shared Jenkins library for standard infra pipeline stages."
5. "Separate pipelines per environment. Never same pipeline deploys to dev AND prod without gate."
