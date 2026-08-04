# Hybrid Connectivity - Complete Deep Dive

## What Hybrid Means

```
Your company has:
├── On-premises data centers (legacy servers, Oracle DBs, AD, MQ, mainframes)
├── AWS (new applications, cloud-native workloads)
├── Maybe Azure (M365, Copilot)
└── All need to talk to each other securely and reliably

Hybrid connectivity = the network plumbing connecting these.
```

## Why On-Prem Still Exists

```
├── Active Directory (source of truth for identity)
├── Oracle databases (massive, licensed, expensive to migrate)
├── Mainframes (COBOL apps running since 1990s)
├── IBM MQ (messaging between legacy systems)
├── File servers (petabytes of shared drives)
├── VoIP/telephony (PBX systems)
├── Physical devices (printers, scanners, factory equipment)
└── Regulatory: some data MUST stay on-prem
```

---

## Connection Options

### Site-to-Site VPN

```
What: IPSec tunnel from on-prem router → AWS VPN endpoint over internet
Bandwidth: 1.25 Gbps per tunnel (2.5 Gbps with ECMP)
Latency: variable (20-100ms, depends on internet)
Cost: ~$36/month (AWS side)
Setup: hours (software config)
Use: backup to DX, dev/test, low bandwidth, quick setup
Don't use: production latency-sensitive, high bandwidth, regulatory (internet path)
```

### Direct Connect (DX)

```
What: physical fiber from your DC → AWS (bypasses internet entirely)
Bandwidth: 1 / 10 / 100 Gbps (dedicated, guaranteed)
Latency: consistent, low (2-5ms)
Cost: $220-$16,400/month (port) + $0.02/GB data out
Setup: weeks-months (physical cable)
Use: production, high bandwidth, consistent latency, regulated industries
```

### Both Together (Enterprise Standard)

```
├── Primary: Direct Connect (fast, reliable)
├── Backup: VPN (always-on, auto-failover via BGP)
├── DX fails → traffic auto-routes over VPN (30-60 sec)
├── DX recovers → traffic returns to DX
└── Always have connectivity. Never fully down.
```

---

## Direct Connect - Physical Setup

### DX Location

```
A colocation facility (Equinix, Interxion, CoreSite) where:
├── AWS already has routers installed (permanent, always there)
├── AWS backbone fiber already connects the location to AWS regions
├── Ports ready for customers to connect
└── You just order a cross-connect cable from your rack to AWS rack

AWS doesn't set this up per customer. It's already there.
Think: train station already built. You just buy a ticket.
```

### How Your Router Gets There

```
Option 1: Your DC is AT the DX location (colocated) → just cross-connect
Option 2: Your DC is elsewhere → "last mile" fiber/MPLS from DC to DX location
Option 3: Partner (Megaport) handles it → they have presence at DX location
Option 4: AWS Interconnect Last Mile → AWS arranges fiber to DX location
```

### Physical Chain

```
Your DC → [last mile WAN] → DX Location (Equinix) → cross-connect → AWS router
                                                            │
                                                     AWS backbone
                                                            │
                                                    AWS Region (VPCs)
```

---

## Logical Components (On Top of Physical)

### VIF (Virtual Interface) = Lane on the Highway

```
One physical cable. Multiple logical lanes (VLANs).

Physical DX (10G fiber) can carry:
├── VLAN 100 → Transit VIF → DX Gateway → TGW → all VPCs
├── VLAN 200 → Public VIF → AWS public services (S3 endpoint)
└── VLAN 300 → another Transit VIF (if needed)

Same cable. Different VLAN tags. Different destinations.
Each packet tagged with VLAN number → AWS routes accordingly.

Transit VIF: enterprise choice (one VIF → DX Gateway → TGW → all accounts)
Private VIF: legacy (one VIF → one VPC, doesn't scale)
Public VIF: for AWS public endpoints over DX (rare)
```

### DX Gateway = Global Bridge

```
├── Connects: VIFs to TGWs
├── Global resource (not regional)
├── One DX → DX Gateway → up to 3 TGWs in different regions
├── One physical cable serves multiple regions
└── Routes traffic to correct regional TGW based on destination CIDR
```

### How Traffic Flows

```
Pod (10.1.5.23) calls Oracle DB (172.16.5.50):

1. Pod sends packet (VPC CNI: pod has real VPC IP on node's ENI)
2. Packet hits subnet route table: 172.16.0.0/12 → TGW
3. TGW route table: 172.16.0.0/12 → DX Gateway attachment
4. DX Gateway → picks Transit VIF
5. Transit VIF → VLAN tagged → physical fiber
6. AWS router at Equinix → cross-connect → your router at Equinix
7. Your router (BGP knows route) → WAN/internal network → DC → Oracle

Total: ~3-5ms (regional DX), ~70-80ms (transatlantic)
```

---

## BGP (Automatic Failover)

```
Both DX and VPN advertise SAME routes via BGP.
DX preferred (shorter AS-path).
VPN is backup (longer AS-path, less preferred).

DX fails:
├── BFD detects: < 1 second
├── BGP withdraws DX routes
├── Only VPN routes remain → traffic shifts to VPN
├── Automatic. No human intervention.
└── When DX recovers → routes re-advertised → traffic returns to DX

BFD = sub-second detection (without BFD: BGP hold timer = 30-90 sec)
```

---

## Redundancy Pattern

```
MINIMUM for production: dual DX at dual locations + VPN backup

Connection 1: 10G at Equinix Dublin (Location A)
Connection 2: 10G at Interxion Dublin (Location B) ← DIFFERENT building
VPN: over internet (third backup)

Why different locations:
├── Same location: fire/power = both connections die
├── Different locations: one dies, other survives
└── VPN: different infrastructure entirely (internet vs fiber)
```

---

## DNS (Hybrid Resolution)

```
On-prem needs AWS names: Route53 Inbound Endpoint
├── On-prem DNS forwards → Inbound Endpoint → Route53 resolves

AWS needs on-prem names: Route53 Outbound Endpoint + Resolver Rule
├── Rule: *.corp.company.com → forward to on-prem DNS (172.16.1.10)
├── Shared via RAM to all accounts
└── All VPCs automatically resolve on-prem names
```

---

## DX Console Items Mapped

| Console Item | What It Is | Maps To |
|---|---|---|
| Connections | Physical DX port (the fiber cable) | 10G cable at Equinix |
| Virtual Interfaces | Logical lanes (VLAN) on the cable | Transit VIF → carries traffic to DX Gateway |
| LAGs | Bundle multiple cables = more bandwidth | 2×10G = 20G (same location only) |
| Direct Connect Gateways | Global bridge (VIFs → TGWs) | Routes to correct region |
| Virtual Private Gateways | Legacy (DX → one VPC directly) | Don't use. Use TGW instead. |
| Transit Gateways | Regional hub (connects all VPCs) | Your TGW02 with 60+ VPCs |
| Interconnect - multicloud | DX → also reach Azure/GCP via partner | Multi-cloud connectivity |
| Interconnect - last mile | Get fiber from your DC to DX location | Solves "my DC isn't at Equinix" |

---

## End-to-End Setup Order

```
1. Physical (weeks): order connections + cross-connects + router at DX location
2. DX Gateway (minutes): create global resource
3. TGW (minutes): create per region (if not existing)
4. Associate DX Gateway ↔ TGWs: link them
5. Create Transit VIFs: connect physical cable to DX Gateway (picks VLAN)
6. Configure router BGP: match VIF settings (ASN, peer IP, VLAN tag)
7. Attach VPCs to TGW: via RAM sharing
8. Update route tables: VPC RT (on-prem CIDR → TGW), TGW RT (on-prem → DX GW)
9. DNS: Resolver endpoints + forwarding rules
10. VPN backup: set up in parallel, BGP with longer AS-path
```
