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
