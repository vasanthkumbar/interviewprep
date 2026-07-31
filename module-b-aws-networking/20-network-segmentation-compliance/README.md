# Topic 20: Network Segmentation for Compliance

## Table of Contents
- [What It Is](#what-it-is)
- [Why Compliance Demands It](#why-compliance-demands-network-segmentation)
- [Segmentation Layers](#segmentation-layers)
- [PCI-DSS Network Segmentation](#pci-dss-network-segmentation)
- [HIPAA Network Requirements](#hipaa-network-requirements)
- [Implementation with TGW](#implementation-with-tgw-route-tables)
- [Defense in Depth](#defense-in-depth-multiple-layers)
- [Architecture Decisions](#architecture-decisions)
- [Interview Talking Points](#interview-ready-talking-points)
- [References](#references)

---

## What It Is

Network segmentation = dividing your network into isolated zones where traffic between zones is controlled or blocked. For compliance (PCI-DSS, HIPAA), this isn't optional - it's a requirement auditors check.

---

## Why Compliance Demands Network Segmentation

```
PCI-DSS: "Systems that store, process, or transmit cardholder data must be
          segmented from systems that don't."

Why? If EVERYTHING is in scope, you must apply PCI controls EVERYWHERE.
If you segment: only the cardholder data environment (CDE) is in PCI scope.
Everything outside the segment = out of scope = less audit, less cost.

Without segmentation: 500 servers in PCI scope (audit all 500)
With segmentation:    20 servers in CDE segment (audit only 20)
```

---

## Segmentation Layers

```
Layer 1: Account Separation (strongest)
├── PCI workloads in dedicated AWS accounts
├── Account boundary = hard security boundary
└── Different IAM, different billing, different blast radius

Layer 2: TGW Route Table Isolation (network-level)
├── PCI VPCs in dedicated RT with NO routes to non-PCI
├── Even if account boundary fails, network blocks cross-traffic
└── Network team controls (workload teams can't bypass)

Layer 3: Network Firewall (inspection)
├── Traffic between zones passes through firewall
├── Firewall enforces: only specific allowed flows
└── Logs everything for audit evidence

Layer 4: Security Groups (instance-level)
├── PCI instances only allow PCI CIDRs
├── Defense in depth (if route table misconfigured, SG still blocks)
└── Application team manages within their VPC

Layer 5: NACLs (subnet-level, stateless)
├── Subnet-level deny rules for cross-zone traffic
├── Rarely needed if TGW + SG are correct
└── Extra layer for high-sensitivity (belt + suspenders + duct tape)
```

---

## PCI-DSS Network Segmentation

```
┌─────────────────────────────────────────────────────────────────────┐
│                       TGW Route Table Design                         │
│                                                                       │
│  RT-PCI (PCI VPCs use this):                                        │
│  ├── Routes TO: other PCI VPCs only                                 │
│  ├── Routes TO: PCI shared services (PCI-specific logging, HSM)     │
│  ├── Routes TO: on-prem PCI enclave (via DX, separate path)        │
│  ├── NO route to: non-PCI VPCs                                      │
│  ├── NO route to: internet                                          │
│  └── NO route to: non-PCI on-prem segments                         │
│                                                                       │
│  RT-NonPCI (standard VPCs use this):                                │
│  ├── Routes TO: non-PCI VPCs, shared services, internet, on-prem   │
│  ├── NO route to: PCI VPCs                                          │
│  └── PCI CIDRs not present = structurally unreachable               │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

```
Architecture:

┌──────────────┐        ┌──────────────┐
│ PCI VPCs     │        │ Non-PCI VPCs │
│ (card data)  │        │ (everything  │
│              │        │  else)       │
│ RT-PCI       │        │ RT-NonPCI    │
└──────┬───────┘        └──────┬───────┘
       │                       │
       │    NO ROUTES BETWEEN THEM
       │                       │
       ▼                       ▼
  TGW (shared)            TGW (shared)
       │                       │
       ▼                       ▼
  PCI DX path             Standard DX path
  (on-prem PCI           (on-prem general
   enclave only)          network)
```

---

## HIPAA Network Requirements

Similar to PCI but for health data (PHI - Protected Health Information):

```
HIPAA requirements:
├── PHI must be encrypted in transit (TLS mandatory)
├── Access to PHI systems must be logged and auditable
├── PHI systems must be isolated from general-purpose systems
├── Network access restricted to minimum necessary
└── Audit trail of all network flows touching PHI
```

```
Implementation:
├── HIPAA VPCs in separate OU with region-locking SCP
├── Dedicated TGW route table (RT-HIPAA)
├── No internet access (PrivateLink for AWS services)
├── VPC Flow Logs mandatory (all traffic, not just rejected)
├── Network Firewall logging all flows to/from HIPAA zone
├── Encryption enforced (SCP denies unencrypted EBS/RDS/S3)
└── On-prem access only via dedicated HIPAA DX path
```

---

## Implementation with TGW Route Tables

### Minimal PCI Architecture

```
TGW with 3 route tables:

RT-PCI:
├── 10.100.0.0/20 → PCI-App VPC
├── 10.100.16.0/20 → PCI-DB VPC  
├── 10.100.32.0/20 → PCI-Logging VPC
├── 172.16.100.0/24 → DX (PCI on-prem enclave)
└── (NO other routes - can't reach non-PCI)

RT-Standard:
├── 10.1.0.0/16 → all non-PCI VPCs (propagated)
├── 10.200.0.0/20 → Shared Services
├── 0.0.0.0/0 → Egress VPC
├── 172.16.0.0/12 → DX (general on-prem)
└── (NO PCI routes - can't reach PCI)

RT-Shared:
├── All routes (shared services needs to reach everything)
├── PCI shared services route
└── Non-PCI shared services route
```

### What Auditors Look For

```
PCI QSA (Qualified Security Assessor) checks:
├── Can non-PCI systems reach PCI? NO (show route tables)
├── Can PCI reach internet? NO (show no default route)
├── Is traffic logged? YES (show VPC Flow Logs + Firewall logs)
├── Are there any paths around segmentation? NO (show all RTs)
├── Is segmentation tested? YES (show penetration test results)
└── Evidence: TGW route table exports, firewall deny logs, flow logs
```

---

## Defense in Depth (Multiple Layers)

```
For PCI compliance, one layer isn't enough. Auditors want MULTIPLE independent controls:

Layer 1 - Account separation:
└── PCI in account 111, Non-PCI in account 222 (IAM boundary)

Layer 2 - TGW route table:
└── RT-PCI has no routes to non-PCI CIDRs (network unreachable)

Layer 3 - Network Firewall:
└── Even if route existed, firewall would deny (explicit deny rule)

Layer 4 - Security Group:
└── PCI instances allow only PCI CIDRs inbound

Layer 5 - NACL:
└── PCI subnets deny non-PCI CIDR ranges

For breach to occur: ALL 5 layers must fail simultaneously.
Auditor's response: "This is well-architected segmentation." ✓
```

---

## Architecture Decisions

| Decision | Guidance |
|----------|----------|
| Separate accounts for PCI? | Yes - strongest isolation. Reduces PCI audit scope to those accounts only. |
| Shared TGW or separate? | Shared TGW, separate route tables. Simpler than multiple TGWs. |
| PCI internet access? | No. Use PrivateLink for AWS services. No egress route. |
| Shared services access from PCI? | Yes, but only PCI-specific shared services (logging, HSM). Not general shared. |
| On-prem DX path? | Separate TGW route for PCI on-prem traffic (never mixes with non-PCI). |
| How many layers? | Minimum 3 (account + route table + SG). 5 for highest compliance. |

---

## Interview-Ready Talking Points

1. "PCI segmentation reduces audit scope. 500 servers → only 20 in scope if properly segmented. Saves months of audit effort and millions in compliance cost."

2. "TGW route tables are the primary network segmentation: no route = structurally unreachable. Even a misconfigured security group can't override a missing route."

3. "Defense in depth: account boundary + TGW route table + Network Firewall + security group + NACL. All five must fail for a breach."

4. "PCI VPCs have no internet access, no route to non-PCI VPCs, and a separate DX path to on-prem PCI enclave. Complete isolation."

5. "Auditors want evidence: TGW route table exports showing no cross-zone routes, firewall deny logs, flow logs showing no traffic crossing boundaries, and pen test results confirming isolation."

---

## References

- [PCI-DSS on AWS](https://docs.aws.amazon.com/whitepapers/latest/pci-dss-scoping-on-aws/pci-dss-scoping-on-aws.html)
- [Network Segmentation Best Practices](https://docs.aws.amazon.com/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/network-segmentation.html)
- [HIPAA on AWS](https://docs.aws.amazon.com/whitepapers/latest/architecting-hipaa-security-and-compliance-on-aws/architecting-hipaa-security-and-compliance-on-aws.html)
- [VPC Security Best Practices](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-best-practices.html)
