# Infrastructure Requirements Gathering

## Why This Matters for This Role

Hiring manager said: "help define infrastructure requirements" and "feature intake from programme teams."
This role takes requests from app teams and translates to infrastructure design.

## The Process

```
Programme Team: "We need infrastructure for a new payment service"
    │
    ▼
YOU gather requirements:
├── What is the application? (web app, API, batch, data pipeline)
├── What tech stack? (Java/.NET, containers, serverless)
├── What environments? (dev, staging, prod)
├── What connectivity? (internet-facing? internal? on-prem integration?)
├── What data? (PCI? HIPAA? personal data? classification?)
├── What performance? (requests/sec, latency requirements, throughput)
├── What availability? (99.9%? 99.99%? DR requirements?)
├── What compliance? (regulatory constraints, audit needs)
├── What integration? (other systems it talks to, on-prem dependencies)
└── What timeline? (when do they need it live?)
    │
    ▼
YOU produce:
├── Infrastructure design document (TAD/HLD)
├── Architecture diagrams (network, deployment, security)
├── Cost estimate
├── Risk assessment
├── Implementation plan (IaC templates, pipeline config)
└── Handover to deployment (or deploy yourself)
```

## Requirements Template

```
1. APPLICATION PROFILE
   ├── Name, owner, business criticality (Tier 1/2/3)
   ├── Technology stack
   └── Expected traffic/data volumes

2. COMPUTE REQUIREMENTS
   ├── Type: VMs, containers, serverless, PaaS
   ├── Sizing: CPU, memory, storage
   ├── Scaling: auto-scale rules, min/max
   └── OS: Linux/Windows, versions

3. NETWORK REQUIREMENTS
   ├── Internet-facing or internal only?
   ├── On-prem connectivity needed?
   ├── Which other services does it call?
   ├── DNS requirements (custom domain?)
   └── Load balancing (L4/L7, TLS termination)

4. SECURITY & COMPLIANCE
   ├── Data classification (PCI, HIPAA, internal, public)
   ├── Encryption requirements (at rest, in transit)
   ├── Authentication/authorization model
   ├── Network segmentation needs
   └── Audit/logging requirements

5. AVAILABILITY & DR
   ├── SLA target (uptime %)
   ├── RPO/RTO (how much data loss, how fast recovery)
   ├── Multi-AZ? Multi-region?
   └── Backup/restore requirements

6. OPERATIONS
   ├── Monitoring & alerting needs
   ├── Deployment frequency
   ├── Support model (who's on-call?)
   └── Patching/maintenance windows
```

## Key Interview Points

1. "I translate business requirements into infrastructure specifications. I ask the right questions before designing."
2. "Requirements gathering prevents: over-engineering (too expensive) and under-engineering (fails under load)."
3. "Data classification drives everything: PCI app gets isolated VPC + encryption + inspection. Internal app gets standard."
4. "I produce: design doc + diagrams + cost estimate + implementation plan. Not just a drawing."
5. "I push back on requirements that don't make sense (99.999% for an internal dashboard = overkill + expensive)."
