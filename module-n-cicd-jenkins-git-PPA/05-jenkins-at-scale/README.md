# Jenkins at Enterprise Scale

## Architecture (Multi-Team, High Availability)

```
┌─────────────────────────────────────────────────────────────────┐
│                    JENKINS ENTERPRISE                             │
│                                                                   │
│  ┌─────────────────────┐                                        │
│  │ Jenkins Controller   │ (HA: active/standby or EFS-backed)    │
│  │ (master)            │                                        │
│  │ ├── Job configs     │                                        │
│  │ ├── Credentials     │                                        │
│  │ ├── Shared libs     │                                        │
│  │ └── User management │                                        │
│  └──────────┬──────────┘                                        │
│             │                                                    │
│   ┌─────────┼──────────────────────────┐                       │
│   ▼         ▼         ▼         ▼      ▼                       │
│ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌──────────┐                │
│ │Agent│ │Agent│ │Agent│ │Agent│ │K8s Plugin│                │
│ │(EC2)│ │(EC2)│ │(EC2)│ │(EC2)│ │(pods)    │                │
│ │Linux│ │Win  │ │Docker││GPU  │ │ephemeral │                │
│ └─────┘ └─────┘ └─────┘ └─────┘ └──────────┘                │
│  static    static   static   static   dynamic (scale to 0)    │
│                                                                   │
│  Teams:                                                          │
│  ├── Folder: Team-Payments (own pipelines, restricted creds)    │
│  ├── Folder: Team-Fraud (isolated, can't see Payments)          │
│  ├── Folder: Platform-Infra (Terraform pipelines)               │
│  └── Folder: AI-Team (GPU agents, model training)               │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

## High Availability

```
Option 1: Active/Standby (simple)
├── Primary Jenkins on EC2 with EBS
├── Standby in another AZ
├── JENKINS_HOME on EFS (shared storage) or replicated EBS
├── ALB health check → if primary fails, standby takes over
└── RTO: 5-10 minutes (standby starts, loads config)

Option 2: Jenkins on Kubernetes (modern)
├── Jenkins controller as K8s deployment (auto-restart on failure)
├── JENKINS_HOME on EFS/PVC (persistent)
├── Agents: K8s plugin spins pods on demand (ephemeral, scale to zero)
├── Pro: auto-healing, auto-scaling agents, no EC2 management
└── This is the enterprise-recommended pattern

Option 3: CloudBees (commercial Jenkins)
├── HA built-in (active/active controllers)
├── RBAC, audit, compliance features
├── Expensive but reduces operational burden
└── For: heavily regulated enterprises that need support contract
```

## Multi-Team Governance

```
Folder-based isolation:
├── Each team gets a Jenkins FOLDER
├── Folder has: own credentials, own pipelines, own views
├── Team can't see or trigger other team's pipelines
├── RBAC: Team-Payments members → admin on /Payments folder only
└── Credentials scoped to folder (payment DB creds not visible to fraud team)

Shared Libraries (DRY):
├── Global library: common pipeline stages (lint, scan, deploy, notify)
├── Teams call: @Library('infra-pipeline') _ in their Jenkinsfile
├── Library maintained by platform team (versioned in Git)
├── Prevents: 50 teams copy-pasting same Terraform pipeline code
└── Updates: change library once → all teams benefit next run

Pipeline Templates:
├── "Want to deploy Terraform?" → use template X (pre-built, secure)
├── "Want to build Docker?" → use template Y
├── Teams fill in variables, don't write pipeline from scratch
└── Ensures: security scanning, credential handling, approval gates
```

## Credential Management at Scale

```
NEVER in Jenkinsfile or environment variables (visible in logs).

Pattern for enterprise:
├── Jenkins Credentials Store (basic):
│   ├── Encrypted on disk
│   ├── Scoped per folder (team isolation)
│   └── OK for: simple setups, few credentials

├── HashiCorp Vault (enterprise):
│   ├── External secrets management
│   ├── Jenkins Vault plugin fetches at runtime
│   ├── Short-lived tokens (expire after pipeline)
│   ├── Audit trail (who accessed what secret, when)
│   └── Best for: regulated environments, many secrets, rotation

├── AWS IAM Roles (for AWS deployments):
│   ├── Jenkins agent EC2 has instance profile
│   ├── Profile allows sts:AssumeRole into target accounts
│   ├── No keys stored anywhere
│   └── Best for: AWS-focused deployments

├── OIDC Federation (modern, keyless):
│   ├── Jenkins → STS AssumeRoleWithWebIdentity → temp creds
│   ├── Zero stored secrets
│   ├── Short-lived (minutes)
│   └── Best for: new implementations
```

## Scaling Agents

```
Static agents (always running):
├── EC2 instances dedicated to Jenkins
├── Pro: always available (no spin-up time)
├── Con: costs money even when idle
├── Use for: frequent builds that need fast response

Dynamic agents (on-demand):
├── EC2 Plugin: Jenkins launches EC2 on demand, terminates when done
├── Kubernetes Plugin: spin pod per build (cleanest)
├── Docker Plugin: run build in container on agent host
├── Pro: scale to zero (cost = zero when idle)
├── Con: 30-60 sec spin-up time per build
├── Use for: infrequent builds, large team (many pipelines, bursty)

Enterprise pattern:
├── 2-3 static agents (fast, for hot-path pipelines)
├── K8s dynamic agents (scale for burst: 50 parallel builds during deploy window)
└── Specialized agents: GPU agent (for AI builds), Windows agent (for .NET)
```

## Monitoring Jenkins

```
├── Build queue length: if growing → need more agents
├── Build duration trend: if increasing → investigate (slow tests? network?)
├── Failure rate: if > 10% → broken tests or flaky infrastructure
├── Agent utilization: if < 30% → over-provisioned (save cost)
├── Credential access audit: who used what secret (Vault audit log)
└── Plugin vulnerabilities: Jenkins plugins are #1 attack vector (scan weekly)
```

## Key Interview Points

1. "Jenkins on K8s with ephemeral agents. Scale to zero when idle. Clean per-build (no state leakage between builds)."
2. "Folder-based RBAC: team isolation. Credentials scoped to folder. Teams can't see each other's secrets or pipelines."
3. "Shared libraries for DRY: one Terraform pipeline template used by all 50 teams. Platform team maintains."
4. "HashiCorp Vault for credentials at scale. Short-lived tokens, audit trail, automatic rotation."
5. "No keys stored in Jenkins. IAM roles on agents (instance profile) or OIDC federation (zero secrets)."
6. "Monitor: queue length (need agents?), failure rate (flaky?), duration trend (degrading?), plugin vulns."
