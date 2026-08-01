# CI/CD Complete Guide - Enterprise Production Pattern

## The Full Picture (End-to-End)

```
DEVELOPER writes code
    │
    ▼
GIT REPO (code lives here)
    │ webhook
    ▼
JENKINS (orchestrates everything)
    │ spins up
    ▼
EKS POD (build agent - runs the pipeline)
    │ builds
    ▼
ECR (stores Docker images)
    │ deploys via
    ▼
HELM (packages and deploys to Kubernetes)
    │ creates
    ▼
EKS (runs the application - pods, configmaps, services)
    │ routes traffic via
    ▼
ISTIO (service mesh - traffic routing, mTLS, canary)
    │ app reads config from
    ▼
CONFIGMAP (application settings - DB URLs, feature flags)
    │ secrets from
    ▼
EXTERNAL SECRETS (pulls from AWS Secrets Manager into K8s)
```

---

## Each Component

### Git Repo (Source Control)
- All code lives here: app code, infra code, config, pipeline definitions
- Branching: trunk-based (short-lived branches, merge to main fast)
- PR: review before merge. CI runs on PR. CD runs on merge.
- Webhook: sends HTTP POST to Jenkins when events happen (push, merge)

### Webhook (The Trigger)
- GitHub/Bitbucket sends notification to Jenkins: "merge happened"
- Jenkins receives, triggers the pipeline for that repo
- No polling. Instant. Configured at repo or org level.

### Jenkins/CloudBees (Orchestrator)
- Operations Center: manages multiple controllers (one per team)
- Controllers: isolated Jenkins instances per team/domain
- Shared Libraries: reusable pipeline code (400+ functions)
- Agents: ephemeral K8s pods (scale to zero when idle)

### EKS Build Agents (Where Pipelines Execute)
- Dedicated EKS cluster for CI/CD workloads
- Pod template defines: what container image (pre-built with tools)
- Image has: terraform, aws-cli, docker, helm, kubectl, scanners pre-installed
- Pod created per build, pipeline runs, pod deleted (clean every time)

### ECR (Container Registry)
- Stores Docker images (private, secure)
- EKS pulls images natively (IAM-based, no extra credentials)
- Tags = versions: app:1.25.0, app:1.26.0
- Lifecycle policy: delete old images after 90 days

### Helm (K8s Package Manager)
- Chart: template defining what K8s objects to create
- Values: per-environment settings (replicas, CPU, memory, config)
- helm upgrade: renders template + values, applies to K8s
- One chart, many environments. DRY.

### Kubernetes/EKS (Where Apps Run)
- Deployment: run X copies of this container
- Pod: one running instance (container + sidecar)
- Service: internal DNS + load balancing across pods
- Namespace: isolation per team/environment
- Rolling update: zero-downtime version swap

### ConfigMap (Application Configuration)
- K8s object holding settings as YAML
- Mounted as file into pods (app reads on startup)
- Contains: DB URLs, MQ settings, feature flags, pool sizes
- Separate from code: change config without rebuilding image

### External Secrets (Credentials)
- Operator that pulls secrets from AWS Secrets Manager into K8s
- Never stores passwords in Git
- Pod gets credentials injected as env var at startup
- Rotatable: change in Secrets Manager, pods pick up new value

### Istio (Service Mesh)
- Envoy sidecar injected into every pod (transparent)
- Traffic routing: canary (5% new, 95% old), blue/green
- mTLS: all service-to-service encrypted automatically
- Retries/timeouts/circuit breaking: without app code changes
- Observability: latency, errors, request counts per service

---

## CI Pipeline (Build + Test + Package)

```
Triggered: automatically on PR/merge

1. CHECKOUT: clone app repo
2. BUILD: compile (mvn/npm/gradle)
3. TEST: unit tests + integration tests
4. SECURITY SCAN: SonarQube (code quality + vulnerabilities)
5. DOCKER BUILD: create container image
6. PUSH TO ECR: store image with version tag
7. VERSION TAG: git tag + artifact registry build info

Result: tested, scanned image in ECR. Ready for deployment.
```

---

## CD Pipeline (Deploy)

```
Triggered: MANUALLY (Build with Parameters: version + environment)

1. GATE CHECK: change ticket valid? Off-peak? (prod only)
2. PULL CONFIG: read helm values + app props from config repo
3. HELM DEPLOY: render chart + values, apply to EKS
4. KUBERNETES: rolling update (new pods start, old drain, zero downtime)
5. VERIFY: health checks pass? rollout complete?
6. POST-DEPLOY: metrics to monitoring, notify team

Gates per environment:
├── Dev: auto-deploy on merge (no gate)
├── QA: manual trigger (no approval needed)
├── Preview: manual trigger (stakeholder validates)
└── Prod: manual trigger + change ticket + approval + off-peak
```

---

## Same Code, Different Environments

### Application (Docker + Helm)
```
Same image across all environments.
Different VALUES per env:
├── values-dev.yaml:  replicas: 2,   cpu: 0.5, memory: 1Gi
├── values-qa.yaml:   replicas: 5,   cpu: 1,   memory: 2Gi
├── values-prod.yaml: replicas: 110, cpu: 3,   memory: 6Gi
```

### Infrastructure (Terraform)
```
Same MODULE across all environments.
Different TFVARS per env:
├── dev.tfvars:  vpc_cidr=10.1.128.0/22, instance=t3.small, multi_az=false
├── qa.tfvars:   vpc_cidr=10.1.64.0/21,  instance=m5.large, multi_az=true
├── prod.tfvars: vpc_cidr=10.1.0.0/20,   instance=m5.2xlarge, multi_az=true
```

---

## Promotion Path

```
Day 1: CI builds image (v1.25.0) → ECR. Auto-deploy → dev.
Day 2: Manual trigger → QA. Regression tests pass.
Day 3: Manual trigger → preview. Business validates.
Day 4: Manual trigger → prod (3AM, change ticket, approval). Zero downtime.

Rollback: deploy previous version (same pipeline, old tag).
```

---

## Microservices on Kubernetes

```
One microservice = one Deployment in K8s

microservice (business concept)     → Deployment (K8s manages it)
instance of the app                 → Pod (one running copy)
how many copies                     → Replicas
how others find me                  → Service (DNS + load balancing)
my settings                         → ConfigMap
my passwords                        → Secret (External Secrets)
my team/env                         → Namespace
resources                           → requests/limits (CPU, memory)
health                              → Probes (liveness + readiness)
traffic routing                     → Istio VirtualService
deploy new version                  → Rolling Update
package everything                  → Helm Chart
```

---

## Auto-Scaling

```
HPA (Horizontal Pod Autoscaler): scales PODS
├── CPU > target → add pods (up to max)
├── CPU < target → remove pods (down to min)
└── Defined per Deployment

Karpenter: scales NODES (EC2 instances)
├── Pods pending (can't fit) → launch new node
├── Node empty → terminate node
└── Automatic, reactive

Together: HPA adds pods → pending → Karpenter adds nodes → pods run
```

---

## Enterprise Controls

```
├── Change ticket for production (ITSM validation)
├── Approval gate (human approves before prod apply)
├── Off-peak enforcement (prod deploys 1AM-5AM only)
├── Security scanning mandatory (quality gate blocks if critical issues)
├── No concurrent deploys (one at a time per service)
├── Audit trail (who deployed what, when, which ticket)
├── Metrics to monitoring (deploy event correlated with performance)
├── Shared library enforces gates (teams can't skip)
├── Credentials in vault (never in code, never in pipeline tool)
└── Ephemeral agents (nothing persists between builds)
```

---

## Interview Confidence Statements

1. "I design CI/CD PLATFORMS - shared libraries used by 30+ teams. One-line pipeline files for teams. Centralized security gates."

2. "CI: auto on merge. Build, test, scan, push image. If quality gate fails, nothing deploys."

3. "CD: manual promotion. Prod requires change ticket + approval + off-peak. Same image all envs, different config."

4. "Build agents are ephemeral K8s pods. Pre-built images. Scale to zero. Clean every time."

5. "Config separated from code. Helm values per env. Change settings without rebuilding."

6. "Secrets never in Git. External Secrets pulls from Secrets Manager at pod startup."

7. "Istio for canary: 5% to new, monitor, then 100%. Rollback = set weight to 0%."

8. "Infrastructure via Terraform: same module, different tfvars. Plan, approve, apply."

9. "Same pipeline all envs. Gates increase as you move right."

10. "Every deploy event sent to monitoring. Correlate with performance. Alert on regression."
