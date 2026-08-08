# 10 Most Asked DevOps Interview Questions

---

## 1. What is CI/CD? Explain the difference.

```
CI (Continuous Integration):
├── Developers merge code to main branch frequently (multiple times/day)
├── Every merge triggers: build → unit tests → integration tests
├── Catches bugs early (not 2 weeks later at release)
└── Tools: Jenkins, GitHub Actions, GitLab CI, CodeBuild

CD (Continuous Delivery):
├── Code is ALWAYS in a deployable state
├── After CI passes → artifact ready to deploy (but manual approval)
└── One-click deploy to production

CD (Continuous Deployment):
├── After CI passes → auto-deploys to production (no manual step)
└── Every commit that passes tests goes live

Pipeline: Code → Build → Test → Stage → (Approval) → Production
```

---

## 2. What is Infrastructure as Code (IaC)? Why use it?

```
IaC = manage infrastructure (servers, networks, DBs) using code files, not clicking in consoles.

Why:
├── Repeatable: same code → same infrastructure every time
├── Version controlled: Git history of all infra changes
├── Reviewable: PR/MR before infra changes (like code review)
├── Testable: validate before apply
├── Self-documenting: code IS the documentation
└── Recoverable: disaster? Re-run the code. Infrastructure rebuilt.

Tools:
├── Terraform (multi-cloud, most popular)
├── AWS CDK (AWS, using TypeScript/Python)
├── CloudFormation (AWS, YAML/JSON)
├── Ansible (config management + some provisioning)
└── Pulumi (multi-cloud, general-purpose languages)
```

---

## 3. Explain Docker (containers) vs VMs.

```
VM:
├── Full OS (Windows/Linux) per application
├── Heavy (GB), slow to start (minutes)
├── Hypervisor (VMware, Hyper-V) runs multiple VMs on one server
└── Isolated but resource-hungry

Container:
├── Shares host OS kernel, only packages the APP + its dependencies
├── Light (MB), fast to start (seconds)
├── Docker engine runs many containers on one host
└── Isolated enough for most use cases, very efficient

When to use what:
├── Containers: microservices, APIs, web apps (90% of modern workloads)
├── VMs: legacy apps, different OS needed, strict security isolation
└── Both: VMs host the container runtime (EKS nodes = EC2 VMs running containers)
```

---

## 4. What is Kubernetes? Why not just Docker?

```
Docker: runs ONE container on ONE host.
Kubernetes: runs THOUSANDS of containers across MANY hosts.

Kubernetes handles:
├── Scheduling: which host runs which container
├── Scaling: too much traffic? Add more containers automatically (HPA)
├── Self-healing: container dies? Restart it. Node dies? Reschedule elsewhere.
├── Load balancing: distribute traffic across containers (Services)
├── Rolling updates: deploy new version gradually, rollback if broken
├── Service discovery: containers find each other by name (DNS)
└── Config/secrets: inject configuration without rebuilding images

Key objects:
├── Pod: smallest unit (1+ containers)
├── Deployment: manages replicas + rolling updates
├── Service: stable network endpoint for pods
├── Ingress: external traffic → internal services (L7 routing)
└── Namespace: logical isolation within a cluster
```

---

## 5. What is a Jenkins pipeline? Declarative vs Scripted?

```
Pipeline = automated workflow defined AS CODE (Jenkinsfile in repo).

Declarative (preferred):
├── Structured, opinionated syntax
├── Easier to read, less error-prone
├── pipeline { agent, stages, steps, post }
└── Best for: 90% of pipelines

Scripted:
├── Full Groovy programming language
├── More flexible, more complex
├── node { stage { ... } }
└── Best for: complex logic, dynamic stages

Typical pipeline:
pipeline {
    agent any
    stages {
        stage('Build')   { steps { sh 'mvn package' } }
        stage('Test')    { steps { sh 'mvn test' } }
        stage('Deploy')  { steps { sh 'kubectl apply -f k8s/' } }
    }
    post {
        failure { slackSend "Build failed!" }
    }
}
```

---

## 6. How do you handle secrets in a DevOps pipeline?

```
NEVER:
├── Hardcode in code
├── Commit to Git
├── Pass as plain environment variables in logs
└── Store in Jenkinsfile/Dockerfile

DO:
├── AWS Secrets Manager / SSM Parameter Store
├── HashiCorp Vault
├── Jenkins credentials store (masked in logs)
├── GitHub/GitLab CI secrets (injected at runtime)
└── Kubernetes Secrets (encrypted at rest with KMS)

Pipeline pattern:
├── Pipeline pulls secret at runtime from vault/secrets manager
├── Injects as environment variable (masked from logs)
├── Never written to disk
└── Rotated automatically (Secrets Manager auto-rotation)
```

---

## 7. What is GitOps?

```
GitOps = Git is the single source of truth for EVERYTHING (code + infrastructure + config).

Principle:
├── Desired state defined in Git (YAML, HCL, manifests)
├── Automated agent watches Git for changes
├── Detects drift: actual state != Git state → auto-corrects
└── No manual kubectl/terraform commands (everything via Git PR)

Tools:
├── ArgoCD (Kubernetes GitOps - most popular)
├── Flux (Kubernetes GitOps)
└── Terraform + Atlantis (infra GitOps)

Flow:
├── Developer raises PR (change Kubernetes manifest or Terraform)
├── Review + approve
├── Merge to main
├── ArgoCD/Flux detects change → applies to cluster automatically
└── Drift? Agent reverts back to Git state.
```

---

## 8. Explain blue/green vs canary deployment.

```
Blue/Green:
├── Two identical environments: Blue (current) + Green (new)
├── Deploy new version to Green
├── Test Green thoroughly
├── Switch ALL traffic: Blue → Green (instant flip, usually DNS/ALB)
├── Rollback: switch back to Blue (instant)
└── Downside: 2x infrastructure cost during deployment

Canary:
├── Deploy new version to SMALL subset (5% of traffic)
├── Monitor: errors, latency, business metrics
├── If OK: increase (10% → 25% → 50% → 100%)
├── If bad: rollback (only 5% of users affected)
└── Downside: slower rollout, needs good monitoring

Rolling (third common option):
├── Replace instances one-by-one (or batch)
├── Old and new running simultaneously during rollout
├── No extra infrastructure needed
└── Downside: harder to rollback (mix of old+new during deploy)
```

---

## 9. What monitoring/observability do you set up?

```
Three pillars:
├── METRICS: numbers over time (CPU, memory, request count, error rate)
│   Tools: CloudWatch, Prometheus + Grafana, Datadog
│
├── LOGS: event records (what happened, when, why)
│   Tools: CloudWatch Logs, ELK Stack, Splunk
│
├── TRACES: request flow across services (end-to-end path)
│   Tools: X-Ray, Jaeger, Datadog APM

What to monitor:
├── Golden signals: latency, traffic, errors, saturation (USE/RED method)
├── Alerts on: error rate >1%, latency >500ms p99, CPU >80%
├── Dashboards: team-level (service health), exec-level (SLA/uptime)
└── On-call: PagerDuty/OpsGenie → alert → runbook → resolve

Key: you DON'T just collect metrics. You ALERT on them and have RUNBOOKS to respond.
```

---

## 10. How do you handle a production incident?

```
1. DETECT: alert fires (monitoring, customer report, synthetic canary)
2. TRIAGE: severity? P1 (revenue impact) / P2 (degraded) / P3 (minor)
3. COMMUNICATE: incident channel, status page update, stakeholders notified
4. MITIGATE: stop the bleeding FIRST (rollback, scale up, feature flag OFF)
   └── Mitigation != root cause fix. Get users working FIRST.
5. INVESTIGATE: logs, traces, metrics, recent changes (deployments in last 2h)
6. FIX: apply permanent fix (after mitigation is holding)
7. POST-MORTEM: blameless review within 48h
   ├── What happened (timeline)
   ├── Why (root cause: 5 whys)
   ├── What prevented faster detection/recovery
   ├── Action items (prevent recurrence)
   └── Share learnings (team/org)

Key phrase: "Mitigate first, investigate second. Rollback is always valid."
```
