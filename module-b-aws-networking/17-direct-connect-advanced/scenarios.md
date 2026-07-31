# Direct Connect - Scenarios

## Scenario 1: Design DX for Production Enterprise

> "You're connecting a new enterprise to AWS. They have 2 data centers, 100 AWS accounts, and need 99.99% connectivity uptime. Design the Direct Connect architecture."

**Answer:**
```
Architecture: Maximum Resiliency (4 connections, 2 locations, 2 DCs)

DC-1 → DX 10G → Location-A (Equinix Ashburn) → DX Gateway → TGW
DC-1 → DX 10G → Location-B (CoreSite Reston) → DX Gateway → TGW
DC-2 → DX 10G → Location-C (Equinix Chicago) → DX Gateway → TGW (DR region)
VPN backup → TGW (always-on, auto-failover via BGP)

DX Gateway: global, connects to TGW in us-east-1 + us-west-2 + eu-west-1
Transit VIF: one per DX connection → DX Gateway → TGW

BGP configuration:
├── AS-path shorter on primary DX (preferred path)
├── BFD enabled (sub-second failure detection)
├── VPN advertises same routes with longer AS-path (last resort)
└── Failover time: < 10 seconds with BFD

Cost: 4 × 10G = ~$6,600/month + data transfer
Justification: one hour of connectivity loss = $500K revenue impact
```

## Scenario 2: DX Link Failed - Traffic Not Failing Over to VPN

> "Primary DX connection went down. VPN backup exists. But traffic isn't failing over - applications still timeout. What's wrong?"

**Answer:**
```
Common causes:

1. BGP session down but routes not withdrawn:
   ├── BGP hold timer too long (default 90 sec = 90 sec of black-hole)
   ├── Fix: reduce hold timer to 10-30 sec. Enable BFD (sub-second).
   
2. VPN not advertising same routes:
   ├── DX advertises 10.0.0.0/8 via BGP
   ├── VPN is static (not BGP) → doesn't advertise anything → no failover path
   ├── Fix: use dynamic VPN with BGP (not static)
   
3. Asymmetric routing:
   ├── Traffic goes out via VPN but return path still tries DX (broken)
   ├── AWS side still prefers DX for return traffic
   ├── Fix: ensure DX routes are fully withdrawn (BGP) before VPN kicks in
   
4. TGW route table still has DX route:
   ├── TGW propagation from DX gateway attachment still showing
   ├── Route hasn't been withdrawn yet
   ├── Fix: wait for BGP convergence, or use blackhole route on DX failure

Debug steps:
├── Check BGP session state: is it actually down or just degraded?
├── Check TGW route table: is VPN route present? Is DX route gone?
├── Check on-prem router: is it advertising to VPN tunnel?
└── Trace: where does the packet get stuck?
```

## Scenario 3: Need More Bandwidth Than Single 10G DX

> "You're transferring 15 Gbps of data during peak. Single 10G DX is saturated. Options?"

**Answer:**
```
Option 1: LAG (Link Aggregation Group)
├── Bundle 2 × 10G = 20G logical link
├── LACP aggregation (single logical connection)
├── Must be same DX location, same speed
├── Pro: simple, one logical connection
├── Con: both links at same location (redundancy concern)

Option 2: Two separate 10G connections (ECMP)
├── 2 × 10G at different locations
├── BGP ECMP (Equal-Cost Multi-Path) distributes traffic
├── Pro: bandwidth + redundancy
├── Con: traffic distribution not perfectly 50/50

Option 3: Upgrade to 100G
├── Single 100G connection
├── Pro: massive headroom
├── Con: expensive ($16K/month), available only at select locations

Option 4: Reduce traffic volume
├── Is all 15G necessary to cross DX?
├── S3 traffic: use Transfer Acceleration or direct S3 endpoint
├── Logs: compress before sending
├── Backups: schedule off-peak, use Snowball for bulk

Recommendation: 2 × 10G at different locations (bandwidth + redundancy).
```

## Scenario 4: Connecting DX to Multiple Regions

> "You have DX in us-east-1 but need to reach VPCs in eu-west-1 and ap-southeast-2 from on-prem. Do you need DX in each region?"

**Answer:**
```
NO. One DX → DX Gateway → TGWs in multiple regions.

DX Gateway is GLOBAL:
├── Single DX in Ashburn → Transit VIF → DX Gateway
├── DX Gateway attached to:
│   ├── TGW us-east-1
│   ├── TGW eu-west-1
│   └── TGW ap-southeast-2
└── On-prem reaches all regions through ONE physical connection

Latency consideration:
├── On-prem → DX (us-east-1) → DX Gateway → TGW eu-west-1: ~80-100ms
├── On-prem → DX (eu-west-1) directly: ~10-20ms
└── If EU latency matters: get DX in EU too (not mandatory, but better UX)

Recommendation:
├── Primary DX in region closest to main DC (us-east-1 for US DC)
├── DX Gateway connects to all regional TGWs
├── If specific region needs low latency: add local DX there
└── Always: VPN backup to each region independently
```

## Scenario 5: MACsec Requirement for Financial Compliance

> "Auditor says all data in transit must be encrypted, including the Direct Connect fiber. What are the options?"

**Answer:**
```
Option 1: MACsec (Layer 2 encryption on DX)
├── Wire-speed encryption (no performance penalty)
├── AES-256 on every frame
├── Available: 10G and 100G dedicated connections only
├── Not available: 1G or hosted connections
├── Select DX locations only (check availability)
├── Requires: compatible router on your side (MACsec-capable)
└── Best: true wire-level encryption, zero latency impact

Option 2: IPSec VPN over DX (Layer 3 encryption)
├── Create VPN tunnel that routes over DX (not internet)
├── Encrypted at IP layer (standard IPSec)
├── Available on ANY DX connection (1G, 10G, hosted)
├── Performance: limited to 1.25 Gbps per tunnel (VPN limit)
├── For higher: multiple tunnels with ECMP
└── Trade-off: adds overhead, reduces effective bandwidth

Option 3: Application-level TLS (Layer 7)
├── All apps use TLS/HTTPS between on-prem and AWS
├── Doesn't protect non-TLS protocols (database native protocol)
├── Not sufficient for "all data in transit" requirement
└── Complement to MACsec/IPSec, not replacement

Recommendation for financial services:
├── If 10G+ dedicated: MACsec (best - zero performance impact)
├── If 1G or hosted: IPSec VPN over DX (available everywhere)
├── Either satisfies "encrypted in transit" for auditors
└── Document: which method, which connections, evidence for audit
```
