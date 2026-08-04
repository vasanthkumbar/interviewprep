# Advanced Networking - Production Scenarios

---

## Scenario 1: Design Secure Outbound for 50 Accounts

### Question

> "50 AWS accounts. Applications need to call external APIs (Stripe, Twilio, vendor services). Security team says: only approved domains, all outbound logged, no direct internet from any VPC. Design it."

### Answer

```
Architecture:
├── All VPCs: NO NAT, NO IGW. Route 0.0.0.0/0 → TGW.
├── TGW routes 0.0.0.0/0 → Inspection VPC (Network Firewall)
├── Network Firewall: stateful domain allow-list
│   ├── ALLOW: *.stripe.com, *.twilio.com, *.amazonaws.com
│   └── DENY: everything else (default deny)
├── After inspection: TGW routes to Egress VPC (centralized NAT)
├── Egress VPC: 3 NAT Gateways (multi-AZ) → IGW → internet
├── Gateway endpoints in every VPC: S3 + DynamoDB (bypass NAT, free)
├── Logging: Network Firewall logs ALL connections to S3 (audit)
└── New domain needed: PR to Terraform → review → deploy → active

Cost:
├── Network Firewall: ~$1,200/month (3 AZ + traffic)
├── NAT (centralized): ~$100/month
├── Saved: $4,800/month (no per-VPC NAT)
└── Net: cheaper AND more secure

If firewall down: VPC endpoints for AWS services still work (safety net).
Exception process: team requests domain → security reviews → PR → merged → live.
```

---

## Scenario 2: EKS Pods Can't Pull Images After Removing NAT

### Question

> "You removed NAT Gateways from all VPCs (moved to centralized egress). Now EKS pods in one account can't start - ImagePullBackOff error. Other accounts work fine. Diagnose."

### Answer

```
ImagePullBackOff = pod can't pull container image from ECR.

Check in order:

1. VPC Endpoints:
   Does this VPC have: ecr.api + ecr.dkr + S3 gateway endpoint?
   Other accounts work → they probably have endpoints. This one doesn't.
   Fix: add ECR interface endpoints + S3 gateway endpoint to this VPC.

2. If endpoints exist, check:
   ├── Private DNS enabled on ECR endpoints? (must be YES)
   ├── Security group on endpoint: allows inbound 443 from pod subnet?
   ├── S3 gateway endpoint associated with pod subnet's route table?
   └── Any of these wrong = ECR unreachable

3. If no endpoints (relying on centralized egress):
   ├── Does VPC route table have: 0.0.0.0/0 → TGW? (check)
   ├── Is TGW attachment in correct route table? (association check)
   ├── Is egress VPC NAT healthy? (CloudWatch check)
   └── Is Network Firewall allowing ECR domains? (*.amazonaws.com in allow-list?)

Most likely cause: VPC was migrated to centralized egress but nobody added 
VPC endpoints. Other accounts have endpoints (set up by baseline). This one was 
missed (maybe manually created, not via AFT baseline).

Fix: add endpoints. Prevention: AFT baseline deploys endpoints to EVERY account.
```

---

## Scenario 3: Vendor Needs Access to Your API - How to Expose Securely

### Question

> "A third-party vendor (Saviynt) needs to call your internal API. They're in their own AWS account (peered or VPN'd to you). How do you expose your service without giving them full VPC access?"

### Answer

```
Option A: PrivateLink (recommended)
├── Your side: put NLB in front of API → create Endpoint Service
├── Vendor side: creates Interface Endpoint → gets private IP for your API
├── Vendor can ONLY reach your API (not entire VPC)
├── Traffic: vendor → endpoint → AWS backbone → your NLB → your API
├── No TGW needed between you and vendor
├── Works even with overlapping CIDRs
└── You control: who can create endpoints (approval required)

Option B: TGW with restricted RT (if vendor already on your TGW)
├── Vendor VPC associated to RT-3rdParty
├── RT-3rdParty: routes ONLY to your API VPC (nothing else)
├── Network Firewall: only allows vendor CIDR → your API CIDR on port 443
├── SG on your API: allows only vendor CIDR + port 443
├── More access than PrivateLink (vendor has network path to your VPC)
└── Defense in depth: RT restriction + firewall + SG

Option C: VPC Lattice (if HTTP and both in your org)
├── Define your API as Lattice service
├── Auth policy: "only vendor's IAM role can invoke"
├── Vendor calls: http://my-api.network.lattice.amazonaws.com
├── No TGW, no PrivateLink, no NLB
└── Best for: inter-org HTTP services with IAM auth

Recommendation: PrivateLink for external vendors (most secure, least exposure).
Lattice for internal cross-account (if HTTP, IAM auth acceptable).
TGW + firewall: if already on TGW and need non-HTTP.
```

---

## Scenario 4: Reduce Network Costs - $15K/Month Bill

### Question

> "Monthly network costs: $15K. Breakdown: TGW processing $5K, NAT processing $4K, data transfer $3K, VPC endpoints $2K, DX $1K. CFO wants 30% reduction. Where do you cut?"

### Answer

```
Target: save $4,500/month (30% of $15K)

NAT processing ($4K → $1K, save $3K):
├── Add S3 gateway endpoint to ALL VPCs (S3 traffic = free, no NAT)
│   Likely 50% of NAT traffic is S3 → save $2K immediately
├── Add DynamoDB gateway endpoint (same: free, no NAT)
├── ECR traffic: interface endpoints for ECR (image pulls bypass NAT)
└── Result: only truly EXTERNAL traffic goes through NAT

TGW processing ($5K → $3.5K, save $1.5K):
├── Identify: which VPC pairs transfer MOST data? (Flow Logs + Athena query)
├── High-traffic pairs (>5TB/month between same-domain services):
│   Move to VPC sharing or VPC peering (no TGW processing fee)
├── Example: Service-A ↔ Service-B = 3TB/month = $60/month on TGW
│   VPC sharing: $0 for same-VPC traffic
└── Move top 5 talkers to shared VPC or peering = save $1.5K

VPC endpoints ($2K → $1.5K, save $500):
├── Audit: are all 50 accounts using per-VPC endpoints?
├── Centralize: shared VPC endpoints (6 endpoints instead of 300)
├── Keep per-VPC: only S3/DDB gateway (free) and critical (KMS)
└── Centralize: ECR, Logs, STS (shared via DNS override)

Total savings: $3K + $1.5K + $500 = $5K/month (33% reduction) ✅

Don't touch:
├── DX ($1K): can't reduce (fixed port fee, need it)
├── Data transfer ($3K): already optimized if above changes done
└── These are baseline costs
```

---

## Scenario 5: Design Network for New Microservices Platform (Greenfield)

### Question

> "Building new microservices platform. 30 services, 5 teams, single region. Need: service-to-service communication, external API calls, on-prem database access, PCI isolation for 3 payment services. Design the network architecture."

### Answer

```
Architecture:

┌─ Network Hub Account ──────────────────────────────────────────┐
│ TGW (hub):                                                      │
│ ├── RT-Prod: standard prod VPCs + shared + egress + on-prem    │
│ ├── RT-PCI: PCI VPCs only + PCI shared (isolated)             │
│ └── RT-Firewall: inspection VPC (routes to all)                │
│                                                                  │
│ Inspection VPC: Network Firewall                                │
│ ├── East-west: 5-tuple rules (which service can call which)    │
│ ├── Outbound: domain allow-list (approved external APIs)       │
│ └── PCI: deny-all default, explicit allows only                │
│                                                                  │
│ Egress VPC: centralized NAT (3 AZ)                             │
│ DX Gateway: on-prem connectivity                                │
└─────────────────────────────────────────────────────────────────┘

Service-to-service (27 non-PCI services):
├── Option A: TGW + inspection (today: proven, works with non-HTTP too)
├── Option B: VPC Lattice (future: if all HTTP, IAM auth, simpler)
├── Decision: start with TGW (need on-prem anyway). Evaluate Lattice for HTTP later.
└── High-traffic pairs within same domain: VPC sharing (no TGW cost)

PCI services (3 services):
├── Dedicated VPCs in dedicated account
├── TGW RT-PCI: no non-PCI routes (isolation)
├── No internet route
├── Inspection: deny-all default, only PCI→PCI allowed
├── On-prem: separate DX path to PCI enclave only
└── 5 layers: account + TGW RT + firewall + SG + NACL

External APIs:
├── All outbound: through inspection (domain allow-list)
├── Then: centralized egress (NAT)
├── VPC endpoints: S3, ECR, Logs, STS, KMS (bypass NAT)
└── New domain: PR → security review → merge → active

On-prem database access:
├── DX Gateway → TGW → app VPCs
├── App calls DB via DNS (Route53 Resolver outbound → on-prem DNS)
├── SG: only app CIDRs allowed to on-prem DB port
└── Latency: < 5ms if same-region DX

Per-team isolation:
├── Namespace in EKS (soft isolation within cluster)
├── Separate VPCs per team for hard isolation (if compliance requires)
├── Or: shared VPC per domain (capacity team shares, rates team shares)
└── SGs: team A's pods can't reach team B's pods (unless explicit rule)

Cost estimate:
├── TGW: 10 attachments × $36.50 = $365/month
├── Network Firewall: $864/month (3 AZ)
├── NAT (centralized): $96/month
├── VPC endpoints (centralized): $131/month
├── DX: existing (no new cost)
└── Total network: ~$1,456/month for 30 services
```
