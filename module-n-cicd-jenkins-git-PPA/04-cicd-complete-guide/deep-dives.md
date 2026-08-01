# CI/CD Deep Dives - Concepts Explained

Everything you asked about, explained simply.

---

## What is a ConfigMap?

A Kubernetes object that stores configuration as key-value YAML. App reads it instead of hardcoding settings.

```
Without: DB URL hardcoded in code → change = rebuild app
With:    ConfigMap holds DB URL → change = update ConfigMap → pod restarts → new config

Example ConfigMap:
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-app-config
  namespace: prod-rates
data:
  application.yaml: |
    spring:
      datasource:
        url: jdbc:oracle:thin:@prod-db:1521:mydb
        maximum-pool-size: 50
    log:
      level: ERROR

Pod mounts this as a file → Spring Boot reads it on startup.
```

Config repo provides the DATA → Helm chart creates the ConfigMap → Pod mounts it.

---

## What is Helm?

Package manager for Kubernetes. Like apt-get for Linux but for K8s apps.

```
Without Helm: write 10+ YAML files per service per environment (50 files for 5 envs)
With Helm:    one template + values file per env (template reused)

Chart (template):
├── templates/deployment.yaml:  replicas: {{ .Values.replicas }}
├── templates/service.yaml:     port: {{ .Values.port }}
├── templates/configmap.yaml:   data: {{ .Values.config }}
└── values.yaml:                replicas: 2, port: 8080 (defaults)

Deploy:
helm upgrade my-app chart/ --values values-prod.yaml --set image.tag=1.25.0

Result: Helm fills template with values → applies to K8s → pods created.
```

---

## What is Istio?

Service mesh. Controls traffic between microservices transparently.

```
Without: each app handles retries, encryption, routing itself (inconsistent)
With:    Envoy sidecar proxy in each pod handles it all (app unchanged)

What Istio does:
├── Canary: "5% traffic to new version, 95% to old" (test before full rollout)
├── mTLS: all service-to-service encrypted automatically (zero code changes)
├── Retries: if call fails, retry 3 times automatically
├── Circuit breaking: if service-B failing, stop calling (prevent cascade)
├── Observability: latency, errors per service (without instrumenting app)
└── Rollback: set new version weight to 0% (instant, no redeploy)

Every pod:
┌────────────────────────┐
│ Pod                     │
│ ├── App container       │ (your code, unchanged)
│ └── Envoy sidecar       │ (Istio injected, handles all traffic)
└────────────────────────┘

Traffic: Service-A → Envoy(A) → network → Envoy(B) → Service-B
         (encrypted, retried, traced, metered - all by Envoy, not your code)
```

---

## How Terraform Works With Multiple Environments

Same code (module), different values (tfvars), different state, different account.

```
infra-repo/
├── modules/vpc/main.tf              ← the template (WHAT to build)
├── environments/
│   ├── dev/terraform.tfvars         ← dev values (small, cheap)
│   ├── prod/terraform.tfvars        ← prod values (large, resilient)
│   └── main.tf                      ← calls module with vars

Each environment:
├── Different AWS account (dev=111, prod=333)
├── Different state file (s3://state/dev/tfstate vs s3://state/prod/tfstate)
├── Different CIDR (dev=10.1.128.0/22, prod=10.1.0.0/20)
├── Different sizing (dev=t3.small, prod=m5.2xlarge)
└── Same Terraform code (modules are identical)

Deploy:
├── terraform plan -var-file=environments/prod/terraform.tfvars
├── Shows: "will create VPC 10.1.0.0/20 with m5.2xlarge instances"
├── Approve → terraform apply
└── Infrastructure created in prod account
```

---

## How Jenkins Knows to Run (Webhook)

```
Developer merges PR → GitHub sends HTTP POST → Jenkins triggers pipeline.

Chain:
1. Developer merges PR in GitHub
2. GitHub webhook fires: POST https://jenkins.company.com/github-webhook/
   Body: {"repository": "my-app", "ref": "main", "action": "push"}
3. Jenkins receives → matches to a configured job → triggers pipeline
4. Pipeline runs on EKS pod
5. Deploys to target environment

The link between repo and Jenkins is OUTSIDE the code:
├── GitHub App (org-wide: auto-discovers repos)
├── Or: per-repo webhook in Settings → Webhooks
└── Not a file in the repo (no Jenkinsfile needed for the trigger itself)
```

---

## Where CloudBees Jenkins Runs

```
CloudBees Operations Center + Controllers = pods on EKS

EKS Cluster (dedicated CI/CD account):
├── Operations Center pod (manages all controllers)
├── Controller pods (one per team: rates, platform, data, etc.)
├── Agent pods (ephemeral, created per build, deleted after)
│
├── Node group "controllers": runs OC + controller pods (always on)
└── Node group "agents": runs build pods (scales up/down with demand)

When build triggers:
├── Controller tells EKS: "create pod from podtemplate.yaml"
├── Pod starts with pre-built image (terraform, aws-cli, docker, helm)
├── Pipeline runs inside pod
├── Pod deleted when done
└── Next build: fresh pod, zero state from previous
```

---

## How ECR Image Is Used

```
ECR stores the Docker image. EKS pulls it when creating pods.

CI pipeline: docker build → docker push → image stored in ECR (e.g., my-app:1.25.0)

CD pipeline: helm upgrade --set image.tag=1.25.0
├── K8s creates pod
├── Pod spec says: image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:1.25.0
├── kubelet on the node: pulls image from ECR
├── Container starts from that image
└── App is running

First pull on a node: ~10-20 seconds (download image)
Subsequent pulls (same image cached): instant
```

---

## Microservices Mapped to Kubernetes

```
One microservice = one application doing ONE thing

In Kubernetes:
├── One Deployment (manages pods)
├── X Pods (running copies - could be 2 or 110)
├── One Service (internal DNS + load balancing)
├── One ConfigMap (its settings)
├── One Secret (its credentials)
└── One namespace groups all services of same domain/env

Config repo structure mirrors K8s:
├── microservices/rates/calculator/        → Deployment "calculator" in namespace "prod-rates"
├── microservices/rates/admin-app/         → Deployment "admin-app" in namespace "prod-rates"
├── microservices/capacity/availability/   → Deployment "availability" in namespace "prod-capacity"

helm/values-prod.yaml = how K8s runs it (replicas, CPU, memory)
app/props-prod.yaml = what the app needs (DB URLs, MQ settings)
```

---

## How Auto-Scaling Works (HPA + Karpenter)

```
HPA: scales PODS (more/fewer copies of your app)
├── Watches: average CPU across all pods
├── CPU > 40% → add pods (one by one until CPU drops)
├── CPU < 40% → remove pods
├── You define: min=110, max=130, target=40% CPU
└── Checks every 15 seconds

Karpenter: scales NODES (more/fewer EC2 instances)
├── Watches: are there pods in PENDING state?
├── Pending = no node has room → launch new EC2 instance
├── Node empty = no pods running → terminate EC2 (save money)
└── Reactive: acts when pods can't be scheduled

Together:
Traffic spike → HPA adds pods → pods pending → Karpenter adds nodes → pods run
Traffic drops → HPA removes pods → nodes empty → Karpenter removes nodes

Neither is enabled by default. You configure HPA per-deployment. You install Karpenter.
Kubernetes auto-healing IS default (crashed pod = restarted automatically).
```

---

## ECS vs EKS

```
ECS: AWS-native container orchestration (simpler, AWS-only)
EKS: Kubernetes on AWS (complex, portable, industry standard)

ECS: simpler but locked to AWS. Good for: small teams, few services.
EKS: complex but powerful ecosystem (Helm, Istio, ArgoCD). Good for: enterprise scale.

Both run containers. Different management layer on top.
ECS uses: Task Definitions, Tasks, Services
EKS uses: Deployments, Pods, Services, Helm, Istio
```

---

## What "CI/CD Experience" Means at Principal Level

```
NOT just: "I can write a Jenkinsfile"

It means:
├── DESIGN: pipeline architecture for 30+ teams (shared libraries, standards)
├── BUILD: the CI/CD platform itself (tooling, agents, integrations)
├── GOVERN: security gates enforced for everyone (scan, test, approve)
├── OPERATE: debug failures, optimize speed, maintain infrastructure
├── DECIDE: tool selection, manual vs auto, canary vs rolling
└── MEASURE: deployment frequency, failure rate, lead time (DORA metrics)

You're building the PLATFORM that teams use. Not just one pipeline.
```

---

## Blue/Green vs Canary vs Rolling Update

```
ROLLING UPDATE (default in K8s):
├── Gradually replace old pods with new (one by one)
├── maxSurge: 20% (22 new pods start while old still running)
├── maxUnavailable: 10% (11 old pods can be removed at a time)
├── Zero downtime (always enough pods serving)
├── Rollback: kubectl rollout undo (instant)
└── Use: most deployments (safe, simple)

CANARY (via Istio):
├── Deploy new version alongside old
├── Route 5% traffic to new, 95% to old
├── Monitor: error rate on new version
├── If good: increase to 25%, 50%, 100%
├── If bad: set new version to 0% (instant rollback, no redeploy)
└── Use: high-risk changes, want to test with real traffic

BLUE/GREEN:
├── Two full environments: blue (current) and green (new)
├── Deploy new version to green (zero traffic)
├── Test green independently
├── Switch ALL traffic: blue → green (DNS or load balancer)
├── If bad: switch back to blue (instant)
├── Expensive: running TWO full environments during transition
└── Use: when you need instant full switchover (not gradual)
```

---

## Config Repo vs App Repo vs Infra Repo (Three Repos)

```
APP REPO (application source code):
├── src/ (Java/Node/Python code)
├── Dockerfile
├── tests/
├── Jenkinsfile (CI pipeline: build + test + push image)
└── Purpose: produces a DOCKER IMAGE (artifact)

CONFIG REPO (application configuration):
├── microservices/{domain}/{service}/app/props-prod.yaml (DB URLs, settings)
├── microservices/{domain}/{service}/helm/values-prod.yaml (replicas, resources)
├── global-env-config/prod.yaml (shared settings)
├── istio/profiles/prod.yaml (traffic routing)
└── Purpose: tells K8s HOW to run the app and WHAT config to give it

INFRA REPO (infrastructure-as-code):
├── modules/vpc/ (Terraform VPC module)
├── modules/eks/ (Terraform EKS module)
├── environments/prod/terraform.tfvars
├── Jenkinsfile (CD pipeline: plan + approve + apply)
└── Purpose: creates AWS INFRASTRUCTURE (VPC, EKS, RDS, etc.)

Flow:
Infra repo creates: the platform (VPC, EKS cluster, databases)
App repo builds: the container image (the application)
Config repo defines: how the image runs on the platform (replicas, config, routing)
```
