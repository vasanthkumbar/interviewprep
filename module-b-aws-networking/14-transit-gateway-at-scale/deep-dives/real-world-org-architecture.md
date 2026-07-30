# Real-World Enterprise Network Architecture (From Live Org)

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
│  │  dxgw-us-01 + dxgw01         │                                                │
│  └──┬─────────────────────┬─────┘                                                │
│     │                     │                                                       │
│     ▼                     ▼                                                       │
│  ┌──────────────────┐  ┌──────────────────┐                                     │
│  │ TGW02 (PROD)     │  │ TGW01 (STAGING)  │                                     │
│  │ us-east-1        │  │ us-east-1        │                                     │
│  │ Owner: 350xxx675 │  │ Owner: 350xxx675 │                                     │
│  │                  │  │                  │                                     │
│  │ 60+ VPCs         │  │ ~10 VPCs         │                                     │
│  │ 11 route tables  │  │ 2 route tables   │                                     │
│  │ 8 TGW peerings   │  │ Inspection VPC   │                                     │
│  └────────┬─────────┘  └─────────────────┘                                     │
│           │                                                                       │
│           │ TGW PEERING (8 connections)                                          │
│           │                                                                       │
│  ┌────────┼──────────────────────────────────────────────────────────┐          │
│  │        ├──→ TGW us-east-1 (924xxx395) ← Equinix/Ashburn site     │          │
│  │        ├──→ TGW us-east-1 (108xxx634) ← "Black" environment      │          │
│  │        ├──→ TGW us-east-2 (350xxx675) ← DR region (same account) │          │
│  │        ├──→ TGW eu-west-1 (566xxx353) ← Ireland                  │          │
│  │        ├──→ TGW eu-central-1 (566xxx353) ← Frankfurt             │          │
│  │        ├──→ TGW ap-southeast-2 (927xxx361) ← Sydney              │          │
│  │        ├──→ VMware VDI SDDC (097xxx723)                           │          │
│  │        └──→ VMware ESX (375xxx743)                                │          │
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
TGW02-us-east-1 (11 Route Tables):
│
├── "SharedServices-Trust-EW-Inspect-EGRESS" (main spoke RT)
│   ├── ~30 VPCs: Databricks (prod/dev/datalab/uat), Services Prod,
│   │   Jato, RPA, Flexera, MDM, Digital Registry, AEM, Appgate,
│   │   AFT, Shared-VPC, and more
│   ├── DX Gateways (on-prem access)
│   └── Cross-region peerings (EU, APAC, DR)
│
├── "Inspect-EW-EGRESS" (inspected production + PCI)
│   ├── PCI VPCs: pci-prod-ram, pci-nonprod-ram, mixedpci-prod/nonprod
│   ├── Digital Prod/Staging, Corp Network, VMware, Commvault
│   └── Traffic → forced through inspection
│
├── "NonProd-Trust-EW-Inspect-EGRESS"
│   ├── nonprod-firewall-vpc (924xxx395 account)
│   ├── MWAA dev/stage environments
│   └── Non-production workloads
│
├── "Prod-Trust-EW-Inspect-EGRESS"
│   ├── Fleet Finance Prod, MuleSoft NonPCI
│   ├── ramvpc-Prod, MWAA prod, ALF
│   └── Production workloads with trust + inspection
│
├── "3rdParty-Inspect-EW-EGRESS" (vendor isolation)
│   ├── Saviynt (prod + nonprod)
│   ├── Webfocus, Hashicorp Vault
│   ├── CloudHub (sandbox + POC)
│   └── 3rdPartyEndpointServices VPC
│
├── "VPC-SECURITY-INSPECTION" (firewall VPCs themselves)
│   ├── firewall-prod VPC
│   └── security-inspection VPC
│
├── "EQX-TGW-PEER" (Equinix peering)
│   └── Peering to TGW in 924xxx395 account
│
├── "VMC" (VMware Cloud)
│   ├── VDI SDDC peering
│   └── VMC ESX peering
│
├── "SharedServices-Sandbox-NonPCI"
│   └── sandbox-nonpci VPC
│
├── "SharedServices-Green-NonPCI"
│   └── green-Prod-nonpci VPC
│
└── "VPC-SECURITY-VPN" / "test-workload-to-VPN"
    └── VPN-specific routing (test/legacy)
```

---

## Traffic Flow Examples (In This Architecture)

### Production App → On-Premises

```
Databricks VPC (251xxx561)
  → TGW02 (RT: SharedServices-Trust-EW-Inspect-EGRESS)
  → DX Gateway attachment
  → Direct Connect
  → On-Premises Data Center
```

### PCI App → Another PCI App (Inspected)

```
PCI-prod-ram VPC (350xxx675)
  → TGW02 (RT: Inspect-EW-EGRESS)
  → Route: 0.0.0.0/0 → Firewall VPC
  → AWS Network Firewall inspects
  → TGW02 (RT: VPC-SECURITY-INSPECTION)
  → Route: destination CIDR → target PCI VPC
  → mixedpci-prod VPC
```

### Vendor (Saviynt) → Internal System

```
Saviynt VPC (368xxx588)
  → TGW02 (RT: 3rdParty-Inspect-EW-EGRESS)
  → Route: 0.0.0.0/0 → Firewall VPC
  → Firewall: Saviynt allowed to reach HR only on 443? YES
  → TGW02 (RT: VPC-SECURITY-INSPECTION)
  → Target VPC
```

### Cross-Region (us-east-1 → ap-southeast-2)

```
App in us-east-1
  → TGW02 (RT has static route: APAC CIDR → peering attachment)
  → TGW Peering (encrypted, AWS backbone)
  → TGW in ap-southeast-2 (927xxx361)
  → APAC VPC
```

---

## Multi-Account Participation

```
Accounts attached to TGW02 (partial list):
├── 350xxx675 - Network Hub (owns TGW, firewall VPCs, shared VPCs, PCI VPCs)
├── 924xxx395 - Equinix/ASH (peered TGW, nonprod firewall VPC)
├── 543xxx033 - Application accounts (Jato, RPA, MDM, Flexera, Cleo, MiniTab)
├── 467xxx686 - Digital (Prod, Staging, Appgate, Fleet Finance)
├── 251xxx561 - Data Platform (Databricks dataplanes: prod/dev/datalab/uat)
├── 734xxx944 - Services (Production, Digital Registry, AEM, DevAD)
├── 121xxx932 - MWAA environments (dev/stage/prod)
├── 368xxx588 - Saviynt (identity vendor)
├── 963xxx240 - VMware (ESX prod)
├── 293xxx818 - Staging environments (Cleo, Flexera, Jato, RPA, MDM)
├── 432xxx977 - Fleet Finance (Staging, Digital Staging)
├── 605xxx066 - Commvault (backup)
├── 108xxx634 - "Black" environment (peered TGW)
└── 15+ more accounts
```

---

## Key Architectural Observations

| Pattern | Implementation |
|---------|---------------|
| Centralized hub | One account (350xxx675) owns all TGWs, shared via RAM |
| Prod/Staging separation | TGW02 for prod, TGW01 for staging |
| Inspection | Firewall VPCs on both TGW01 and TGW02 with dedicated RTs |
| PCI isolation | Separate RT (Inspect-EW-EGRESS) for PCI VPCs |
| Vendor isolation | Dedicated RT (3rdParty-Inspect-EW-EGRESS) |
| Multi-region | 5 regions connected via TGW peering from central hub |
| Hybrid connectivity | 2 DX Gateways serving both TGW01 and TGW02 |
| VMware integration | Dedicated VMC route table for VDI/ESX |
| DR | us-east-2 TGW peered for failover |
| Organic growth | "FORMERLY-*" names, legacy TGW-00 pending decommission |
