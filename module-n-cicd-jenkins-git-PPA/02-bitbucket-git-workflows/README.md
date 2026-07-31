# Bitbucket & Git Workflows

## Bitbucket (Atlassian Git Platform)

```
Bitbucket = Git hosting (like GitHub but Atlassian ecosystem)
├── Bitbucket Cloud (SaaS - bitbucket.org)
├── Bitbucket Data Center (self-hosted - enterprise, on-prem)
└── Integrates with: Jira (ticket linking), Jenkins (webhooks), Confluence

Enterprise typically: Bitbucket Data Center (self-hosted for security/compliance)
```

## Git Branching Strategy (Enterprise)

### Gitflow (Traditional Enterprise)

```
main (production-ready code)
├── develop (integration branch)
│   ├── feature/JIRA-123-add-vpc (developer works here)
│   ├── feature/JIRA-456-update-sg
│   └── merged back to develop when complete
├── release/1.2.0 (cut from develop, stabilize, then merge to main)
└── hotfix/JIRA-789-fix-routing (urgent fix from main, merge back to main + develop)

Use when: release cycles, multiple teams, need stability gates
```

### Trunk-Based (Modern, Recommended for Infra)

```
main (always deployable)
├── short-lived branches (< 1 day)
│   ├── feature/add-vpc-endpoint (small change, PR same day)
│   └── fix/update-sg-rule (quick fix)
├── PR → review → merge to main → auto-deploy
└── No long-lived branches (no develop, no release branches)

Use when: infrastructure-as-code, CI/CD, continuous deployment
Enterprise infra teams: trunk-based is preferred (every merge = deployable)
```

## Bitbucket Pull Request Workflow

```
Developer workflow:
1. Clone repo: git clone https://bitbucket.company.com/infra-repo.git
2. Create branch: git checkout -b feature/JIRA-100-new-vpc
3. Make changes (Terraform, Ansible, etc.)
4. Commit: git commit -m "JIRA-100: Add VPC for payments team"
5. Push: git push origin feature/JIRA-100-new-vpc
6. Create PR in Bitbucket UI (or CLI)
7. PR triggers: Jenkins pipeline (validate, plan, scan)
8. Reviewer reviews: code + terraform plan output
9. Approve + merge
10. Merge triggers: Jenkins apply pipeline (deploys to target)

PR requirements (enforce in Bitbucket settings):
├── Minimum 1 approval (2 for production)
├── Build must pass (Jenkins status check)
├── No unresolved comments
├── Branch must be up-to-date with main
└── Specific reviewers required (e.g., security team for SG changes)
```

## Bitbucket + Jenkins Integration

```
Webhook flow:
├── Bitbucket: PR created → webhook → Jenkins
│   └── Jenkins: run validate + plan + post results back to PR
├── Bitbucket: PR merged → webhook → Jenkins
│   └── Jenkins: run plan + approve + apply (deploy)
└── Jenkins: posts build status back to Bitbucket (green check / red X)

Setup:
├── Bitbucket webhook: URL = https://jenkins.company.com/bitbucket-hook/
├── Jenkins: "Bitbucket Branch Source" plugin (discovers branches/PRs)
├── Jenkinsfile in repo root: defines pipeline stages
└── Jenkins posts results: Bitbucket Build Status REST API
```

## Repository Structure for Infrastructure

```
infra-repo/
├── Jenkinsfile                    (pipeline definition)
├── modules/                       (reusable Terraform modules)
│   ├── vpc/
│   ├── ecs-service/
│   └── security-baseline/
├── environments/                  (per-environment configs)
│   ├── dev/
│   │   ├── main.tf
│   │   └── terraform.tfvars
│   ├── staging/
│   └── production/
├── policies/                      (SCPs, Config rules)
├── scripts/                       (helper scripts)
└── docs/                          (architecture decisions)
    └── ADRs/
```

## Branch Protection (Bitbucket Settings)

```
main branch:
├── No direct push (must go through PR)
├── Minimum 2 reviewers for production paths
├── Require passing build (Jenkins must succeed)
├── Require linked Jira ticket (traceability)
├── No force push (preserve history)
└── Auto-merge after approvals (optional, for non-prod)

Feature branches:
├── Naming: feature/JIRA-XXX-description or fix/JIRA-XXX-description
├── Auto-delete after merge (keep repo clean)
└── Max age: 7 days (stale branches = merge conflicts)
```

## Git Best Practices for Infrastructure Teams

```
Commits:
├── Meaningful messages: "JIRA-100: Add VPC endpoint for S3 in payments VPC"
├── NOT: "fix", "update", "wip", "stuff"
├── One logical change per commit (not 5 unrelated changes)
└── Sign commits (git commit -S) for audit trail

PRs:
├── Small (< 400 lines). Large PRs = poor reviews.
├── Description: what, why, link to Jira, terraform plan summary
├── Screenshots of plan output for reviewer
└── Self-review before requesting others

Sensitive data:
├── NEVER commit: passwords, API keys, .tfstate, .env files
├── .gitignore: *.tfstate, .terraform/, *.tfvars (if contains secrets)
├── Pre-commit hooks: scan for secrets (detect-secrets, gitleaks)
└── If accidentally committed: rotate immediately (git history preserves it)
```

## Key Interview Points

1. "Trunk-based for infrastructure: short-lived branches, PR → review → merge → deploy. No long-lived branches."
2. "Bitbucket PR → Jenkins webhook → validate + plan. Merge → Jenkins apply. Build status posted back to PR."
3. "Branch protection: no direct push to main, minimum reviewers, build must pass, Jira ticket linked."
4. "Pre-commit hooks scan for secrets. .gitignore excludes state files and sensitive vars."
5. "Small PRs (< 400 lines) with meaningful messages. Large PRs get rubber-stamped, not reviewed."
6. "Bitbucket Data Center (self-hosted) for enterprise: security, compliance, on-prem control."
