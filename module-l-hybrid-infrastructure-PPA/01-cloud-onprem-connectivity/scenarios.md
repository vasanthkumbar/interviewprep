# Hybrid Connectivity - Scenario-Based Questions

---

## Scenario 1: Design Hybrid Connectivity for Dublin Financial Services Company

### Question

> "Financial services company. DC in Dublin. Migrating to AWS (eu-west-1 primary, us-east-1 secondary). 50 on-prem apps, 10 cloud apps need to communicate. Latency-sensitive Oracle DB calls (<10ms). Design the hybrid network."

### Answer

```
Design:
├── DX: 2 × 10G dedicated at two Dublin locations (Equinix DB1 + Interxion DUB2)
├── VPN: backup over internet (always-on, BGP failover)
├── DX Gateway: global, connected to TGW eu-west-1 + TGW us-east-1
├── Latency-sensitive apps: eu-west-1 (2-3ms to Dublin DC via DX)
├── Non-latency apps: us-east-1 (70-80ms acceptable for batch/async)
├── DNS: Route53 Resolver (inbound + outbound) in shared VPC
├── Identity: AD Connector + IAM Identity Center (federate with on-prem AD)
└── Security: private path only (DX), firewall both sides, no internet for data

DX at Dublin (not Ashburn): because DC is in Dublin = shortest last-mile = lowest latency.
```

---

## Scenario 2: DX Primary Goes Down During Business Hours

### Question

> "10AM Monday. Monitoring alerts: DX Connection 1 down. 200 applications running. Some teams report slower responses. What's happening and what do you do?"

### Answer

```
What happened (automatically):
├── BFD detected link down (sub-second)
├── BGP withdrew VIF 1 routes
├── Traffic shifted to VIF 2 / Connection 2 (3-second blip)
├── Apps: most didn't notice. Some saw 2-3 sec slowness during failover.
└── No outage. Running on single link now.

What you do:
├── Confirm: CloudWatch shows Connection 2 carrying all traffic ✅
├── Communicate: "DX primary down. Auto-failed-over. No outage. Investigating."
├── Assess risk: single link = no redundancy. Postpone prod deploys.
├── Investigate: AWS Support case + contact DX location (Equinix)
├── Monitor: watch Connection 2 health continuously
├── When restored: BGP re-establishes, traffic returns, validate both paths
└── Post-mortem: automate alerting, add quarterly failover drill
```

---

## Scenario 3: Need to Connect AWS to Both On-Prem AND Azure

### Question

> "Company has on-prem DC, AWS (primary cloud), and Azure (for M365/Copilot). Need private connectivity to all three from on-prem. Design?"

### Answer

```
Option A: Separate connections per cloud
├── DX to AWS (10G dedicated at Equinix)
├── ExpressRoute to Azure (separate circuit at same/different location)
├── Both from same DC
├── Pro: independent, no shared failure
├── Con: two circuits to manage, two costs

Option B: Partner fabric (Equinix Fabric / Megaport)
├── One connection from DC to partner fabric (Equinix Fabric)
├── From fabric: virtual connection to AWS DX
├── From fabric: virtual connection to Azure ExpressRoute
├── Pro: one physical presence, multiple cloud connections
├── Con: partner dependency

Option C: AWS Interconnect Multicloud
├── DX connection to AWS
├── From same DX, partner extends to Azure
├── Managed by AWS/partner
└── Newest option

Recommendation: Option A for enterprise (independent, no shared failure).
Each cloud: dedicated private connection. On-prem firewalls inspect traffic to both.
```

---

## Scenario 4: VPC App Can't Reach On-Prem Database

### Question

> "A new application deployed in AWS can't reach the Oracle database on-prem (172.16.5.50). DX is up. Other apps work fine. Diagnose."

### Answer

```
Check in order:

1. VPC Route Table:
   Does the app's subnet have: 172.16.0.0/12 → TGW?
   If MISSING: traffic never leaves the VPC. Add route.

2. TGW Route Table:
   Is the app's VPC associated to a route table that has on-prem routes?
   If wrong RT: VPC might be in "dev" RT without DX route. Fix association.

3. Security Group:
   Does the app's SG allow OUTBOUND to 172.16.5.50:1521?
   Does on-prem firewall allow INBOUND from the VPC CIDR?
   
4. DNS:
   Is the app resolving the hostname? (maybe using IP directly = skip this)
   If hostname: check Resolver outbound rule for *.corp.company.com exists

5. On-prem firewall:
   NEW app = NEW source CIDR. Firewall might not have rule for this VPC's CIDR.
   Fix: add allow rule for the new VPC CIDR (10.1.x.x) → Oracle port 1521.

6. BGP route:
   Is the specific on-prem subnet being advertised via BGP?
   Check: aws directconnect describe-virtual-interfaces → routes received

Most common cause for NEW app: on-prem firewall doesn't allow the new VPC CIDR yet.
Other apps work because their CIDRs were already added to firewall rules.
```

---

## Scenario 5: Migrate DX from Legacy VGW/Private VIF to TGW Pattern

### Question

> "You have 20 VPCs connected to DX via individual Private VIFs (one per VPC). That's 20 VIFs, hitting limits, unmanageable. Migrate to Transit VIF + DX Gateway + TGW without disruption."

### Answer

```
Current state (legacy):
├── 20 Private VIFs (one per VPC via VGW)
├── Each VIF = separate BGP session
├── Hitting VIF limits, hard to manage
└── Adding new VPC = create new VIF (slow, manual)

Target state (modern):
├── 1 Transit VIF → DX Gateway → TGW → all 20+ VPCs
├── One BGP session for everything
├── Adding new VPC = just attach to TGW (minutes, no DX change)
└── Scalable to 5000 VPCs

Migration (zero downtime):
├── Step 1: Create TGW + DX Gateway + Transit VIF (in parallel, not touching existing)
├── Step 2: Attach VPCs to TGW (additive, doesn't remove VGW)
├── Step 3: Add TGW routes for on-prem (172.16.0.0/12 → TGW) to VPC route tables
│   At this point: VPCs have BOTH paths (old VGW + new TGW)
│   Traffic still uses VGW (more specific route or existing connections)
├── Step 4: One VPC at a time:
│   ├── Remove VGW route (172.16.0.0/12 → VGW)
│   ├── Verify: traffic flows via TGW path
│   ├── If works: move to next VPC
│   └── If breaks: re-add VGW route (instant rollback)
├── Step 5: After all VPCs migrated: delete old Private VIFs + VGWs
└── Step 6: Clean up. One Transit VIF serves all. Done.

Timeline: 2-4 weeks (phased, one VPC at a time)
Risk: very low (old and new coexist, rollback = re-add VGW route)
```
