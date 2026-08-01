# Real-World Enterprise Network Architecture (Generic Example)

## Overview

Multi-account, multi-region enterprise with centralized network hub, inspection VPCs, Direct Connect, and TGW peering across 5 regions.

---

## The Global Picture

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           GLOBAL NETWORK ARCHITECTURE                             │
│                                                                                   │
│  On-Premises Data Centers                                                        │
│       │           │                                                               │
│       │ DX-01     │ DX-02 (redundant)                                            │
│       ▼           ▼                                                               │
│  ┌──────────────────────────────┐                                                │
│  │  DX Gateways (2)             │                                                │
│  └──┬─────────────────────┬─────┘                                                │
│     │                     │                                                       │
│     ▼                     ▼                                                       │
│  ┌──────────────────┐  ┌──────────────────┐                                     │
│  │ TGW02 (PROD)     │  │ TGW01 (STAGING)  │                                     │
│  │ us-east-1        │  │ us-east-1        │                                     │
│  │ Owner: NetHub    │  │ Owner: NetHub    │                                     │
│  │                  │  │                  │                                     │
│  │ 60+ VPCs         │  │ ~10 VPCs         │                                     │
│  │ 11 route tables  │  │ 2 route tables   │                                     │
│  │ 8 TGW peerings   │  │ Inspection VPC   │                                     │
│  └────────┬─────────┘  └─────────────────┘                                     │
│           │                                                                       │
│           │ TGW PEERING (8 connections)                                          │
│           │                                                                       │
│  ┌────────┼──────────────────────────────────────────────────────────┐          │
│  │        ├──→ TGW us-east-1 (Colocation account)                    │          │
│  │        ├──→ TGW us-east-1 (Isolated env account)                  │          │
│  │        ├──→ TGW us-east-2 (DR region - same account)             │          │
│  │        ├──→ TGW eu-west-1 (EU account)                           │          │
│  │        ├──→ TGW eu-central-1 (EU account)                        │          │
│  │        ├──→ TGW ap-southeast-2 (APAC account)                    │          │
│  │        ├──→ VMware VDI SDDC                                       │          │
│  │        └──→ VMware ESX                                            │          │
│  └───────────────────────────────────────────────────────────────────┘          │
│                                                                                   │
│  ┌──────────────────┐                                                            │
│  │ TGW-00 (LEGACY)  │ ← PCI transit, being phased out                           │
│  │ us-east-1        │                                                            │
│  │ Trust VPC +      │                                                            │
│  │ Inspection VPC   │                                                            │
│  └──────────────────┘                                                            │
│                                                                                   │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## TGW02 (Production Hub) - Route Table Segmentation

```
TGW02 (11 Route Tables):
│
├── "SharedServices-Trust-EW-Inspect-EGRESS" (main spoke RT)
│   ├── ~30 VPCs: data platform, shared services, application workloads
│   ├── DX Gateways (on-prem access)
│   └── Cross-region peerings (EU, APAC, DR)
│
├── "Inspect-EW-EGRESS" (inspected production + PCI)
│   ├── PCI VPCs, digital production, corporate network, backup services
│   └── Traffic forced through inspection
│
├── "NonProd-Trust-EW-Inspect-EGRESS"
│   ├── Non-production firewall VPC
│   └── Dev/staging workloads
│
├── "Prod-Trust-EW-Inspect-EGRESS"
│   ├── Production workloads with trust + inspection
│
├── "3rdParty-Inspect-EW-EGRESS" (vendor isolation)
│   ├── Identity vendor, secrets management, third-party tools
│   └── Restricted access, inspected
│
├── "VPC-SECURITY-INSPECTION" (firewall VPCs)
│   ├── Production firewall VPC
│   └── Security inspection VPC
│
├── "TGW-PEER" (colocation peering)
│   └── Peering to partner/colocation TGW
│
├── "VMC" (VMware Cloud)
│   ├── VDI SDDC peering
│   └── VMC ESX peering
│
├── "SharedServices-Sandbox-NonPCI"
│   └── Sandbox environments
│
└── "VPC-SECURITY-VPN"
    └── VPN-specific routing
```

---

## Traffic Flow Examples

### Production App → On-Premises

```
App VPC → TGW02 (RT: SharedServices) → DX Gateway → Direct Connect → On-Prem DC
```

### PCI App → Another PCI App (Inspected)

```
PCI VPC → TGW02 (RT: Inspect-EW-EGRESS) → Firewall VPC → TGW02 (RT: VPC-SECURITY-INSPECTION) → Target PCI VPC
```

### Vendor → Internal System

```
Vendor VPC → TGW02 (RT: 3rdParty) → Firewall VPC → inspected → Target VPC (if allowed)
```

### Cross-Region

```
App in us-east-1 → TGW02 (static route: APAC CIDR → peering) → TGW Peering → TGW ap-southeast-2 → APAC VPC
```

---

## Key Architectural Patterns

| Pattern | Implementation |
|---------|---------------|
| Centralized hub | Network Hub account owns all TGWs, shared via RAM |
| Prod/Staging separation | Separate TGWs (TGW02 for prod, TGW01 for staging) |
| Centralized inspection | Firewall VPCs with dedicated route tables |
| PCI isolation | Separate RT for PCI VPCs |
| Vendor isolation | Dedicated RT for third-party VPCs |
| Multi-region | 5 regions connected via TGW peering |
| Hybrid connectivity | 2 DX Gateways serving both TGWs |
| VMware integration | Dedicated VMC route table |
| DR | DR region TGW peered for failover |
| Multi-account | VPCs from 15+ accounts attached to central TGW |
