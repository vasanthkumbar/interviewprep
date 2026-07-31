# Cloud Transformation Patterns

## What "Cloud Transformation" Means in This Context

```
The team is actively migrating workloads from on-prem to cloud.
Not greenfield. Not "already done." In-progress transformation.

Your role: design infrastructure for workloads moving to cloud,
ensure they connect back to on-prem (hybrid), and modernize where possible.
```

## Transformation Approaches

```
Lift-and-shift (rehost): move VM as-is to cloud EC2/Azure VM
├── Fastest, lowest risk
├── No cloud-native benefits
├── Use when: tight timeline, legacy app can't be changed
└── Typical: VMware → EC2, or Azure Migrate

Replatform: minor changes for cloud benefit
├── Self-managed DB → managed (RDS, Azure SQL)
├── Self-managed middleware → managed service
├── Same app code, better infrastructure
└── Use when: quick wins without rewrite

Modernize (refactor): redesign for cloud-native
├── Monolith → microservices (containers, serverless)
├── Takes longest, highest benefit
├── Use when: app needs significant changes anyway
└── Typical: 6-12 months per major app

Retain: stays on-prem (for now)
├── Mainframes, legacy with no cloud path
├── Ultra-low latency to physical devices
├── Regulatory mandate (rare but exists)
└── Connected to cloud via DX/ExpressRoute
```

## Landing Zone as Foundation

```
Before migrating ANY workload, you need:
├── Multi-account structure (Organizations, OUs, SCPs)
├── Networking (TGW/VNet hub, DX/ER, DNS, egress)
├── Identity (SSO federated with on-prem AD)
├── Security baseline (guardrails, logging, monitoring)
├── Account vending (automated provisioning)
└── Cost management (tagging, budgets, attribution)

Then: migrate workloads INTO this governed foundation.
Not: migrate workloads then figure out governance.
```

## Migration Wave Planning

```
Wave 0: Foundation (landing zone, connectivity, identity)
Wave 1: Quick wins (simple apps, no dependencies, low risk)
Wave 2: Core apps (with dependencies - migrate as groups)
Wave 3: Complex (databases, shared services, high-traffic)
Wave 4: Legacy (long-term, maybe never fully migrated)
```

## Key Interview Points

1. "Land the foundation first (landing zone), then migrate workloads into it."
2. "Not everything moves. Hybrid is permanent for most enterprises. Design for coexistence."
3. "Replatform for quick wins (managed DB, managed middleware). Rehost when time is short."
4. "Dependency mapping drives wave planning. Can't migrate App-A if App-B it depends on stays."
5. "I design the target infrastructure, define the migration path, and support the deployment."
