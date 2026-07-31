# AWS DevOps Pipelines

## CodePipeline + CodeBuild

```
Pipeline stages:
├── Source: CodeCommit / GitHub (CodeConnections) / S3
├── Build: CodeBuild (compile, test, package)
├── Deploy: CodeDeploy / CloudFormation / ECS deploy
└── Approval: manual gate before production

buildspec.yml (CodeBuild):
├── install: runtime versions, dependencies
├── pre_build: login to ECR, run lints
├── build: compile, docker build, run tests
├── post_build: push image, generate artifacts
└── artifacts: what to pass to next stage
```

## Infrastructure Pipeline (IaC)

```
For Terraform:
├── Source: Git push to infra repo
├── Plan: terraform plan → output as artifact
├── Review: manual approval (look at plan output)
├── Apply: terraform apply (the plan artifact, not re-plan)
└── Validate: run tests (terratest, config checks)

Key: apply the SAME plan that was reviewed (not re-plan on apply)
```

## Key Interview Points

1. "Plan → Review → Apply. Never auto-apply in production without review."
2. "Apply the plan artifact (not re-plan). Ensures what was reviewed = what's deployed."
3. "CodeBuild for build/test/package. CodeDeploy for deployment strategies (blue/green, canary)."
4. "Infrastructure pipeline separate from app pipeline (different cadence, different risk)."
