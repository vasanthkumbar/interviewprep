# Module N: CI/CD - Jenkins, Bitbucket, Git [PPA]

## Why This Module

Hiring manager confirmed toolchain: **Jenkins, Bitbucket, Git.**
NOT AWS-native (CodePipeline). This team uses self-managed CI/CD.

## Topics

| # | Topic | Status |
|---|-------|--------|
| 1 | [Jenkins Pipelines](01-jenkins-pipelines/README.md) | 🔲 |
| 2 | [Bitbucket & Git Workflows](02-bitbucket-git-workflows/README.md) | 🔲 |
| 3 | [Infrastructure Deployment via Jenkins](03-infrastructure-deployment-via-jenkins/README.md) | 🔲 |
| 4 | [Pipeline Security](04-pipeline-security/README.md) | 🔲 |
| 5 | [Jenkins at Scale](05-jenkins-at-scale/README.md) | 🔲 |

## Key Context

```
├── Jenkins: self-hosted CI/CD (not managed)
├── Bitbucket: Atlassian Git hosting (Server or Cloud)
├── Pipeline: Bitbucket PR → Jenkins webhook → build/test/deploy
├── Infrastructure deploys: likely Terraform/Ansible via Jenkins
├── NOT GitOps with ArgoCD (that's K8s-native, not their stack)
└── "Jenkins at scale" = many teams, many pipelines, shared Jenkins
```
