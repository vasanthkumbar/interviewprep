# CI/CD - Enterprise Scenario-Based Questions

---

## Scenario 1: Bad Production Deploy - Error Spike

### Question

> "A developer deployed a new version to production at 2pm. Within 5 minutes, error rates spiked from 0.1% to 15%. Customers are affected. How do you respond?"

### Answer

**Immediate (first 5 minutes):**
```
├── Rollback: trigger cd-deploy with PREVIOUS version (e.g., v1.22.0 instead of v1.25.0)
│   Or faster: kubectl rollout undo deployment/my-app -n prod
├── Communicate: post in incident channel "rolling back prod"
└── Verify: error rate dropping? Service restored?
```

**Identify (next 30 minutes):**
```
├── Confirm: correlate deploy event with error spike (same timestamp?)
├── What changed: git diff between versions (what code was different?)
├── Why not caught: did it pass QA? Was preview skipped?
├── Actual error: check app logs (what exception? timeout? OOM?)
└── Root cause: e.g., "new code calls a service that exists in QA but not prod"
```

**Prevent (next sprint):**
```
├── Canary deployment: deploy to 5% first, monitor, then 100%
├── Automated rollback: if error rate > 5% within 10 min → auto-rollback
├── Deployment window: prod deploys only off-peak (not 2pm)
├── Preview enforcement: must deploy to preview AND pass before prod allowed
└── Post-mortem: blameless, specific action items, assigned, deadlined
```

---

## Scenario 2: Shared Library Change Breaks 15 Teams

### Question

> "A platform engineer pushes a fix to the shared pipeline library. Within an hour, 15 different teams report pipeline failures. How do you handle this?"

### Answer

**Immediate:**
```
├── git revert the commit in shared library → push to main
│   (all pipelines immediately use reverted code - instant fix)
├── Notify all teams: "Known issue, reverted, pipelines should work now"
└── Verify: re-run one failed pipeline → passes? Confirmed.
```

**Root cause:**
```
├── What changed: function signature modified (broke backwards compatibility)
├── Why not caught: unit tests passed but didn't cover cross-team usage
└── Example: function now requires a NEW parameter old callers don't pass
```

**Prevention:**
```
├── Versioning: tag releases (v1.18.0). Teams pin to version. Upgrade at their pace.
├── Backwards compatibility rule: never remove/rename params, only ADD with defaults
├── Testing before merge: run 5 representative pipelines against the branch
├── Canary for library: deploy to non-prod controller first, wait 24hrs, then prod
├── CODEOWNERS: require 2 approvals for shared library changes
└── Monitoring: alert if > 10 pipelines fail within 30 min (detect before teams report)
```

---

## Scenario 3: Pipeline Takes 45 Minutes - Too Slow

### Question

> "CI pipeline takes 45 minutes. Developers complain about slow feedback. It builds Java, runs 2000 tests, scans with SonarQube, builds Docker image, pushes to ECR. How do you make it faster without reducing quality?"

### Answer

**Measure first (find the bottleneck):**
```
├── Dependency download:  8 min → FIX: cache .m2 repo (→ 30 sec)
├── Unit tests (2000):   15 min → FIX: parallelize into 3 groups (→ 5 min)
├── SonarQube + Docker:  14 min → FIX: run in parallel (→ 7 min)
├── Docker build:         7 min → FIX: layer caching (→ 2 min)
└── Push to ECR:          3 min → already fast
```

**Separate PR vs merge pipeline:**
```
PR pipeline (every push - fast feedback):
├── Compile + 500 critical tests + incremental Sonar scan
└── Total: 8 minutes

Merge pipeline (full quality on merge to main):
├── All 2000 tests + full scan + Docker build + push
└── Total: 15 minutes (with optimizations)
```

**Result: 45 min → 8 min (PR) + 15 min (merge). 70% reduction.**

---

## Scenario 4: Design CI/CD for 20 Teams from Scratch

### Question

> "20 application teams. No consistency - some use scripts, some half-built Jenkins, some kubectl from laptops. CTO says: build a CI/CD platform. All teams on it in 6 months. How?"

### Answer

**Phase 1: Assess (Week 1-2)**
```
├── Interview teams: how do you deploy? what breaks?
├── Map: tech stacks (Java, Node, Python, Lambda, K8s)
├── Find common patterns (80% do similar things)
└── Constraints: compliance, change management, scanning requirements
```

**Phase 2: Design (Week 3-4)**
```
├── One CI/CD tool (Jenkins/CloudBees on EKS)
├── Shared library: 5-10 core pipeline templates
│   ├── pipeline_ci_docker (build + scan + push)
│   ├── pipeline_ci_java (maven + test + sonar)
│   ├── pipeline_cd_helm_eks (deploy to K8s)
│   └── pipeline_cd_terraform (deploy infra)
├── Mandatory gates: security scan, tests, approval for prod
├── Self-service: team fills template → pipeline created
└── Ephemeral agents: K8s pods, pre-built tool images
```

**Phase 3: Build (Month 2-3)**
```
├── Build shared library + agent images + integrations
├── Pilot with 2-3 friendly teams
└── Iterate based on feedback
```

**Phase 4: Onboard (Month 3-5)**
```
├── Wave 1: 5 teams (simplest apps, hand-holding)
├── Wave 2: 10 teams (less help, Wave 1 supports)
├── Wave 3: 5 teams (complex/legacy, may need custom steps)
└── Month 6: all 20 teams onboarded. Old methods killed.
```

**Phase 5: Govern (Ongoing)**
```
├── Metrics: deploy frequency, failure rate, lead time, recovery time
├── Enforcement: only pipeline role can deploy to prod (IAM blocks humans)
├── Continuous improvement: teams request features → platform team adds
└── Standards: "pipeline must complete in < 15 min" (alert if slower)
```

---

## Scenario 5: Deploy Same App to 4 Environments

### Question

> "Dev, QA, preview, prod. Each has different config. Dev should auto-deploy. Prod needs approval + change ticket. Design the pipeline strategy."

### Answer

```
ONE pipeline, FOUR behaviors:

├── Dev: auto-trigger on merge, no gate, latest version, fast
├── QA: manual trigger, pick version, no approval needed
├── Preview: manual trigger, pick version, stakeholder validates
├── Prod: manual trigger, change ticket required, approval gate, off-peak only

Same image across all envs (what's tested = what's deployed).
Different config per env:
├── values-dev.yaml: replicas=2, memory=1Gi
├── values-prod.yaml: replicas=110, memory=6Gi

Pipeline logic:
├── if ENV == prod && no change ticket → FAIL immediately
├── if ENV == prod → require manual approval click
├── if ENV == prod → check time window (1AM-5AM only)
└── All envs: same helm upgrade command, different values file

Promotion path:
├── v1.25.0 → dev (auto, day 1)
├── v1.25.0 → QA (manual, day 2, tests pass)
├── v1.25.0 → preview (manual, day 3, business approves)
├── v1.25.0 → prod (manual, day 4, 3AM, change ticket, approved)
└── Rollback: deploy old version (same pipeline, previous tag)
```

---

## Scenario 6: Secrets Leaked in Pipeline Logs

### Question

> "A developer reports that database credentials appeared in plain text in Jenkins console output. The build log is visible to all team members. How do you respond and prevent?"

### Answer

**Immediate:**
```
├── Rotate the exposed credentials NOW (change password in Secrets Manager)
├── Delete/restrict the build log (if possible in Jenkins: configure log access)
├── Assess: who had access to this log? (all team members = potential exposure)
└── If sensitive (prod DB password): treat as security incident, notify security team
```

**How it happened:**
```
├── Developer used: echo "${DB_PASSWORD}" in pipeline for debugging
├── Or: terraform output printed secrets in plain text
├── Or: application startup logs printed connection string with password
└── Jenkins stores ALL console output (anyone with job access can read)
```

**Prevention:**
```
├── Mask secrets: Jenkins "Mask Passwords" plugin (auto-redacts known credentials)
├── Credential binding: withCredentials() block masks automatically in logs
├── Never echo secrets: shared library enforces (lint pipeline code for echo + secret vars)
├── Terraform: set sensitive=true on outputs (prevents printing)
├── Log access: restrict who can view build logs (RBAC per folder)
├── Audit: scan logs periodically for patterns like passwords, tokens (automated)
└── Training: "never print credentials for debugging. Use vault UI to verify."
```

---

## Scenario 7: Pipeline Needs to Deploy to Multiple AWS Accounts

### Question

> "You have 10 AWS accounts (dev, QA, prod per team). Jenkins runs in a CI/CD account. How does the pipeline authenticate to each target account to deploy?"

### Answer

```
Pattern: Jenkins assumes IAM role in each target account.

CI/CD Account (where Jenkins runs):
├── Jenkins agent pod has: IAM role via IRSA (or EC2 instance profile)
├── This role has permission: sts:AssumeRole on deployment roles in other accounts
└── No credentials stored in Jenkins (role-based, no keys)

Each target account:
├── Has: TerraformDeployRole (or EKSDeployRole)
├── Trust policy: allows CI/CD account's Jenkins role to assume
├── Permissions: scoped to what deployment needs (EKS, ECR, S3, etc.)
└── Condition: PrincipalOrgID (only from our org)

Pipeline code:
├── util_setupCLI_aws(profile: 'target', account: '222222222222')
│   → internally calls: aws sts assume-role → gets temp credentials
│   → sets AWS_PROFILE for subsequent commands
├── terraform apply (uses 'target' profile → deploys in target account)
└── Credentials: temporary (1 hour), auto-expire, no rotation needed

Security:
├── No long-lived keys anywhere
├── Each account has different role (different permissions per env)
├── Dev role: broader (create/destroy). Prod role: restrictive (update only).
├── CloudTrail: logs every AssumeRole (who deployed where, when)
└── SCP: blocks deployment from non-Jenkins roles (only pipeline can deploy)
```

---

## Scenario 8: Two Developers Deploy to Same Environment Simultaneously

### Question

> "Developer A starts deploying v1.25 to QA. While it's running, Developer B starts deploying v1.26 to QA. What happens? How do you prevent issues?"

### Answer

**What happens (without protection):**
```
├── Both helm upgrades run against same K8s namespace
├── Race condition: one overwrites the other
├── Pods in mixed state (some v1.25, some v1.26)
├── Unpredictable behavior, hard to debug
└── Or: Terraform state lock conflict → one fails with "state locked" error
```

**How to prevent:**
```
├── Jenkins: disableConcurrentBuilds() in pipeline options
│   → Only ONE execution at a time per job
│   → Developer B's build QUEUES until A finishes
│
├── Terraform: DynamoDB state locking
│   → First apply locks state, second apply gets "state locked" error
│   → Must wait or manually unlock (safe by design)
│
├── Helm: use --atomic flag
│   → If deploy fails mid-way → auto-rollback to previous state
│   → Never leaves environment in half-deployed state
│
├── Namespace lock (advanced):
│   → K8s admission controller: "only one helm release operation per namespace"
│   → Rejects concurrent operations at K8s level
│
└── Process: queue builds, show message "waiting for build #123 to complete"
```

---

## Scenario 9: Need to Roll Back Infrastructure (Terraform) After Bad Apply

### Question

> "Terraform apply changed a security group and now an application can't reach its database. How do you rollback Terraform?"

### Answer

**Key difference from app rollback: Terraform rollback is harder.**

```
App rollback: deploy old image tag (simple, fast, clean)
Infra rollback: NOT as simple. Terraform doesn't have "undo button."
```

**Options:**
```
Option 1: git revert + re-apply (safest)
├── git revert the commit that made the bad change
├── terraform plan (shows: reverting SG back to old rules)
├── terraform apply (restores previous state)
├── Time: 5-10 minutes
└── Safest: you see exactly what's changing (the plan)

Option 2: terraform apply with old tfvars (if config change)
├── If the change was in tfvars: restore old tfvars file
├── terraform plan → shows revert
├── terraform apply
└── Same as option 1 but for variable-driven changes

Option 3: manual fix (emergency, break glass)
├── aws ec2 authorize-security-group-ingress (add the missing rule via CLI)
├── Restores connectivity immediately (seconds)
├── BUT: now Terraform state doesn't match reality (drift)
├── Must: update Terraform code to match manual fix OR next apply will revert it
└── Use only when: seconds matter (app is DOWN and users are impacted NOW)

WRONG: terraform destroy + terraform apply
├── NEVER destroy and recreate (causes downtime, may lose data)
└── This is the most common mistake junior engineers make
```

**Prevention:**
```
├── Always terraform plan before apply (review the diff)
├── Approval gate (someone else reviews the plan for prod)
├── Use -target for risky changes (change ONE resource, not everything)
├── Automated tests: after apply, run connectivity test (can app reach DB?)
└── Alert: if security group changes in prod → CloudTrail → SNS → immediate notification
```

---

## Scenario 10: Migrating CI/CD from Jenkins to GitHub Actions (or Vice Versa)

### Question

> "Management wants to evaluate moving from Jenkins to GitHub Actions. 200 pipelines, 30 teams. How do you approach this decision and potential migration?"

### Answer

**Evaluate first (don't just migrate):**
```
Why move?
├── Jenkins too complex to maintain? (upgrades, plugins, agents)
├── Want tighter Git integration? (GitHub Actions = native to GitHub)
├── Cost? (Jenkins infra vs GitHub Actions per-minute pricing)
├── Teams already on GitHub? (less context-switching)
└── Or: is this just "shiny new thing" syndrome? (if Jenkins works, why change?)

When to STAY on Jenkins:
├── Heavy investment: 400+ shared library functions already built
├── Complex workflows: multi-account deploys, approval gates, ServiceNow integration
├── Enterprise features: CloudBees gives HA, RBAC, audit, support
├── Teams are productive (it works, don't fix what's not broken)
└── Cost: self-hosted Jenkins may be cheaper than 200 pipelines × GitHub Actions minutes

When to MOVE to GitHub Actions:
├── Maintaining Jenkins is consuming platform team's time (30%+ of capacity)
├── Teams already on GitHub (native integration, no webhook setup)
├── Simpler workflows sufficient (most pipelines are straightforward)
├── Cloud-native direction (no infra to manage, serverless runners)
└── GitHub Actions capabilities have matured (environments, approvals, OIDC)
```

**Migration approach (if decision is: move):**
```
├── Phase 1: New projects on GitHub Actions immediately (no more new Jenkins jobs)
├── Phase 2: Pilot migration - move 5 simple pipelines (validate patterns work)
├── Phase 3: Build reusable workflows (equivalent of shared library for GH Actions)
├── Phase 4: Migrate in waves (10 teams/month, easiest first)
├── Phase 5: Decommission Jenkins (after all pipelines migrated)
└── Timeline: 6-12 months (not a weekend project for 200 pipelines)

Key challenges:
├── Shared library → Reusable Workflows (different pattern, must rewrite)
├── ServiceNow integration → custom action needed
├── Approval gates → GitHub Environments with required reviewers
├── K8s agents → GitHub self-hosted runners on K8s (actions-runner-controller)
├── Credentials → OIDC federation (GitHub → AWS, no stored secrets)
└── Build minutes cost: calculate monthly cost vs Jenkins infra cost
```

**Interview answer:**
> "I wouldn't migrate just because it's newer. I'd evaluate: is Jenkins causing pain? Are we spending too much maintaining it? Do GitHub Actions meet our enterprise requirements (approvals, ITSM, multi-account)? If yes to all: phased migration over 6-12 months. New projects on GH Actions immediately, existing migrate in waves. If Jenkins is working fine: optimize it, don't replace it."
