# Transit Gateway - Scenario-Based Interview Questions

---

## Scenario 1: Design Network for 100-Account Organization

### Question

> "You're joining a company with 100 AWS accounts, currently using VPC peering mesh (200+ peering connections). It's unmanageable - teams create peering ad-hoc, no central control, CIDR conflicts, no inspection. Design the target state."

### Answer

**Target: centralized TGW hub-and-spoke with segmentation.**

```
Network Hub Account:
├── TGW shared via RAM to entire org
├── 6 route tables:
│   ├── RT-Prod-Inspect (prod spokes → forced through firewall)
│   ├── RT-NonProd (dev/staging → egress only, no on-prem)
│   ├── RT-PCI (PCI isolated, no internet)
│   ├── RT-3rdParty (vendors → restricted reach)
│   ├── RT-Firewall (inspection VPC → routes to all spokes)
│   └── RT-Shared (shared services → can reach everything)
├── Inspection VPC (AWS Network Firewall)
├── Egress VPC (centralized NAT)
└── IPAM (non-overlapping CIDRs)
```

**Migration (can't big-bang):**
1. Deploy TGW + route tables + firewall VPC
2. Attach VPCs one at a time (TGW + peering coexist temporarily)
3. Add TGW routes, validate connectivity
4. Remove peering for that VPC
5. Repeat for all 100 accounts (10/week pace)

**CIDR conflicts:** For overlapping VPCs, must re-IP or use PrivateLink (can't route overlapping CIDRs through same TGW).

| Evaluates | Demonstrates |
|-----------|-------------|
| Scalable design | Hub-and-spoke replaces mesh |
| Segmentation | 6 RTs for different trust levels |
| Migration realism | Phased, not big-bang |
| CIDR awareness | Addresses overlaps |

---

## Scenario 2: Vendor Wants VPN, You Want Control

### Question

> "A third-party vendor (Saviynt) needs to access your HR system in AWS. They want a Site-to-Site VPN. Your security team says vendor traffic must be inspected and the vendor should only reach the HR VPC - nothing else. Design this."

### Answer

```
Vendor → VPN → TGW → Firewall VPC (inspect) → TGW → HR VPC only

Setup:
├── Create VPN attachment to TGW
├── Associate VPN to RT-3rdParty
├── RT-3rdParty routes:
│   └── 0.0.0.0/0 → Firewall VPC (all vendor traffic inspected)
├── Firewall rules:
│   ├── ALLOW: vendor-cidr → HR VPC CIDR on port 443 only
│   └── DENY: everything else from vendor
├── RT-Firewall routes:
│   └── HR VPC CIDR → HR VPC attachment (forward allowed traffic)
└── HR VPC SG: allow 443 from vendor CIDR (defense in depth)

What vendor CANNOT do:
├── Reach any other VPC (no routes in RT-3rdParty)
├── Reach internet through your network (no egress route)
├── Scan ports (firewall blocks non-443)
└── Access anything except HR on 443
```

| Evaluates | Demonstrates |
|-----------|-------------|
| Vendor isolation | Dedicated RT, minimal routes |
| Defense in depth | TGW RT + Firewall rules + Security Group |
| Least privilege | Only port 443 to only HR VPC |

---

## Scenario 3: TGW Peering for Multi-Region DR

### Question

> "You have production in us-east-1 with TGW connecting 50 VPCs. You need DR in us-west-2 with database replicas. On failover, applications in us-west-2 must reach on-prem (which connects via DX to us-east-1). Design the cross-region networking."

### Answer

```
Normal state:
  On-prem → DX → TGW-East → prod VPCs (us-east-1)
  TGW-East ← peering → TGW-West (replication traffic only)
  us-west-2: DR VPCs + DB replicas (minimal compute)

Failover:
  On-prem → DX → TGW-East → peering → TGW-West → DR VPCs
  (on-prem still enters via east DX, crosses to west via TGW peering)
```

**Setup:**
```
TGW-East (us-east-1):
├── RT-Prod: 10.2.0.0/16 → peering attachment (DR region routes)
├── Peering attachment associated to RT-DR-Peer
└── RT-DR-Peer: 10.1.0.0/16 routes → prod spoke attachments, 172.16.0.0/12 → DX

TGW-West (us-west-2):
├── RT-DR: 172.16.0.0/12 → peering attachment (on-prem via east)
├── Peering attachment associated to RT-Peering
└── RT-Peering: 10.2.0.0/16 → DR spoke attachments
```

**Key: static routes for peering (no auto-propagation).**

**Better long-term:** DX to both regions (eliminates dependency on east for on-prem access during failover). VPN to west as interim backup.

| Evaluates | Demonstrates |
|-----------|-------------|
| Cross-region routing | Static routes on peering |
| DR awareness | On-prem still reachable during failover |
| Trade-offs | Peering works but DX to both regions is better |

---

## Scenario 4: Debugging "VPC Can't Reach Another VPC"

### Question

> "A developer says their Lambda in VPC-Analytics can't reach an RDS database in VPC-Payments. Both VPCs are attached to the same TGW. What do you check?"

### Answer

**Check in this order:**

```
1. VPC route table (VPC-Analytics):
   Does it have a route for Payments CIDR → TGW?
   Missing → Lambda traffic never enters TGW.
   Fix: add route 10.1.0.0/20 → tgw-xxxxx

2. TGW association (VPC-Analytics attachment):
   Which RT is it associated to?
   Check that RT has a route to Payments CIDR.
   Missing → TGW drops the traffic (no destination).
   Fix: ensure Payments propagates to that RT.

3. TGW association (VPC-Payments attachment):
   Which RT is it associated to?
   Check that RT has a route back to Analytics CIDR.
   Missing → response traffic can't return (asymmetric).
   Fix: ensure Analytics propagates to Payments' RT.

4. Security Groups:
   RDS SG: does it allow inbound on 5432 from Analytics CIDR?
   Lambda SG: does it allow outbound to Payments CIDR on 5432?

5. NACLs:
   Subnet NACLs on both sides: allow the traffic?
   (NACLs are stateless - need both inbound AND outbound rules)

6. DNS resolution:
   Is Lambda resolving the RDS endpoint to the correct private IP?
   If cross-account: is Route53 private zone shared?
```

**Most common cause:** Missing route in VPC route table (Step 1) or missing propagation in TGW RT (Step 2).

| Evaluates | Demonstrates |
|-----------|-------------|
| Systematic debugging | Ordered checklist, not random |
| TGW depth | Knows association + propagation both needed |
| Layered thinking | Route table → TGW → SG → NACL → DNS |

---

## Scenario 5: Cost Optimization - TGW at 200 Accounts

### Question

> "Your TGW bill is $9,000/month (200 attachments × $36.50 + data processing). Finance wants it reduced. Many accounts barely communicate cross-VPC. What do you propose?"

### Answer

**Analysis first:**
```
200 attachments: $7,300/month (fixed)
Data processing: ~$1,700/month ($0.02/GB)

Question: do all 200 accounts NEED TGW attachment?
├── 50 accounts: heavy cross-VPC traffic (need TGW) → keep
├── 80 accounts: only need shared services (DNS, CI/CD) → evaluate
├── 40 accounts: only need internet egress → evaluate
└── 30 accounts: barely communicate → maybe don't need attachment
```

**Optimization strategies:**

```
Strategy 1: VPC Sharing for same-domain clusters
├── 10 microservices in "Payments" domain → one shared VPC instead of 10 attachments
├── Saves: 9 attachments × $36.50 = $328/month
├── Also saves: $0.02/GB between them (now free, same VPC)
└── Apply to 3-4 domains = save ~$1,200/month

Strategy 2: Remove attachments for isolated accounts
├── 30 accounts that barely communicate → do they need TGW?
├── If they only need internet: give them their own NAT (cheaper than TGW)
├── Saves: 30 × $36.50 = $1,095/month
└── Minus: 30 × NAT ($32/month) = $960 cost
└── Net savings: $135/month (small, but cleaner architecture)

Strategy 3: PrivateLink for specific service access
├── 80 accounts only calling shared services (CI/CD, ECR)
├── Instead of TGW: expose services via PrivateLink
├── Saves: 80 × $36.50 = $2,920/month
├── Costs: PrivateLink endpoints ~$7/month each × 80 = $560/month
└── Net savings: ~$2,360/month

Strategy 4: Reduce data processing costs
├── Move S3/DynamoDB traffic to VPC gateway endpoints (free, bypasses TGW)
├── Many accounts route S3 through TGW → NAT → internet → S3 (paying $0.02/GB!)
├── Gateway endpoint: free, direct path
└── Savings depends on S3 traffic volume (often $500-1000/month)
```

**Proposed reduction:**
```
Current: $9,000/month
After VPC sharing: -$1,200
After PrivateLink for light users: -$2,360
After gateway endpoints: -$800
────────────────────────────
Target: ~$4,640/month (48% reduction)
```

| Evaluates | Demonstrates |
|-----------|-------------|
| Cost awareness | Knows TGW pricing model |
| Alternative patterns | VPC sharing, PrivateLink as alternatives |
| Not just cutting | Replaces with appropriate cheaper solutions |
| Data transfer knowledge | Gateway endpoints bypass TGW for S3 |

---

## Scenario 6: Migrate from Peering to TGW in 2 Weeks

### Question

> "30 VPCs across 10 accounts use VPC peering to reach shared services. Security now requires all east-west traffic inspected. 5 VPCs are PCI and must be isolated from the other 25. You have 2 weeks."

### Answer

**Target:** TGW hub-and-spoke with firewall + PCI isolation via route tables.

```
RT-Prod: 25 non-PCI (reach shared svcs + internet, NOT PCI)
RT-PCI: 5 PCI VPCs (reach shared svcs only, NOT non-PCI, NOT internet)
RT-Firewall: inspection VPC (routes to all spokes)
RT-Shared: shared services (reachable from all)
```

**2-week plan:**
```
Week 1: Deploy TGW + RTs + firewall. Attach PCI VPCs first (5).
         Validate: PCI→shared ✅, PCI→non-PCI ❌, PCI→internet ❌
         Remove peering for PCI VPCs.

Week 2: Attach non-PCI in batches (10/day). Validate each batch.
         Remove peering per batch. Final validation Day 10.
```

**Why it works:** TGW + peering coexist during migration. Rollback = re-enable peering.

| Evaluates | Demonstrates |
|-----------|-------------|
| Speed + safety | Phased migration, peering as fallback |
| Segmentation | PCI isolated via RT on day 5 |
| Inspection | All traffic through firewall by end of week 2 |

---

## Scenario 7: One-Way Traffic Debugging

### Question

> "VPC-Orders can reach VPC-Payments but Payments cannot respond back. Both on same TGW. What's wrong?"

### Answer

**Diagnosis: asymmetric routing.** Return path is broken.

**Check in order:**
```
1. TGW RT for Payments: does it have Orders' CIDR?
   NO → Orders' attachment not propagating to Payments' RT. Fix: add propagation.

2. Payments VPC route table: route for Orders CIDR → TGW?
   NO → Payments never sends to TGW. Fix: add VPC route.

3. Orders Security Group: inbound allows Payments CIDR?
   NO → Response blocked at SG. Fix: add inbound rule.
```

**Most common cause:** Missing propagation. Orders propagated to its own RT but forgot to propagate to Payments' RT.

| Evaluates | Demonstrates |
|-----------|-------------|
| Debugging methodology | Ordered: TGW RT → VPC RT → SG |
| Understands bidirectional | Both directions need routes |
| Quick diagnosis | 3 checks, 2 minutes |
