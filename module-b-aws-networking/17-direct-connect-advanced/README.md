# Topic 17: Direct Connect Advanced

## Table of Contents
- [What It Is](#what-it-is)
- [Components](#components)
- [VIF Types](#virtual-interfaces-vifs)
- [Redundancy Patterns](#redundancy-patterns)
- [LAG (Link Aggregation)](#lag-link-aggregation)
- [MACsec Encryption](#macsec-encryption)
- [DX Gateway + TGW Integration](#dx-gateway--tgw)
- [VPN as Backup](#vpn-as-backup-to-dx)
- [Failover Behavior](#failover-behavior)
- [Cost](#cost)
- [Architecture Decisions](#architecture-decisions)
- [Interview Talking Points](#interview-ready-talking-points)
- [References](#references)

---

## What It Is

Direct Connect (DX) is a dedicated private network connection from your on-premises data center to AWS. It bypasses the public internet entirely.

```
Without DX (VPN over internet):
  On-prem → Internet (shared, variable latency, encryption overhead) → AWS
  ├── Bandwidth: limited by your internet pipe
  ├── Latency: variable (50-200ms)
  └── Security: encrypted but traverses public internet

With DX (dedicated fiber):
  On-prem → Dedicated fiber cable → AWS Direct Connect location → AWS
  ├── Bandwidth: dedicated 1/10/100 Gbps
  ├── Latency: consistent, low (~2-5ms typically)
  └── Security: private (never touches internet), optional MACsec encryption
```

---

## Components

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ Your Data   │     │ DX Location      │     │ AWS Region      │
│ Center      │     │ (colocation)     │     │                 │
│             │     │                  │     │                 │
│ Your router │────►│ Cross-connect    │────►│ AWS DX router   │
│             │fiber│ (physical cable) │fiber│                 │
└─────────────┘     └──────────────────┘     └─────────────────┘
                    (Equinix, Megaport,
                     CoreSite, etc.)

Key terms:
├── Connection: the physical port (1G, 10G, 100G)
├── DX Location: the colocation facility where cross-connect happens
├── Virtual Interface (VIF): logical interface on the connection
├── DX Gateway: global resource that connects VIFs to VPCs/TGWs
└── Cross-connect: the actual cable between your router and AWS router
```

<img width="1773" height="967" alt="image" src="https://github.com/user-attachments/assets/cd031129-8290-4fa5-ba48-a61f59ffc196" />


<img width="1754" height="899" alt="image" src="https://github.com/user-attachments/assets/a86326ad-4b64-4a2a-a11a-52bdebe2706a" />


**Gateway LoadBalancer Arch:**
<img width="1792" height="984" alt="image" src="https://github.com/user-attachments/assets/ae7e4c85-6cce-4c5a-b791-66c6d6c7ca84" />

---

## Virtual Interfaces (VIFs)

One physical DX connection can carry multiple VIFs (like VLANs on one cable):

| VIF Type | Connects To | Use Case |
|----------|-------------|----------|
| **Private VIF** | One VPC (via VGW) | Legacy: direct to single VPC |
| **Transit VIF** | TGW (via DX Gateway) | Enterprise: one DX → all VPCs |
| **Public VIF** | AWS public services | S3 public endpoint, route announcements |

```
Enterprise choice: TRANSIT VIF always.

Private VIF (legacy):
├── Connects to ONE VPC only
├── Need 50 VPCs? Need 50 Private VIFs (max 50 per connection)
└── Doesn't scale

Transit VIF (modern):
├── Connects to TGW via DX Gateway
├── ONE Transit VIF → TGW → all 5,000 VPCs
└── This is what you use
```

---

## Redundancy Patterns

### Level 1: Single Connection (NO redundancy - dev only)

```
On-prem ──── DX (one connection) ──── AWS
If cable cut: all connectivity lost until repaired (hours/days)
```

### Level 2: Dual Connection (Same Location)

```
On-prem ──── DX Connection 1 ──── AWS (same DX location)
On-prem ──── DX Connection 2 ──── AWS (same DX location)

If one connection fails: other takes over (BGP failover ~seconds)
If DX location fails: BOTH connections lost (single point of failure)
```

### Level 3: Dual Location (High Resiliency - AWS Recommended)

```
On-prem ──── DX Connection 1 ──── DX Location A (e.g., Equinix Ashburn) ──── AWS
On-prem ──── DX Connection 2 ──── DX Location B (e.g., CoreSite Reston) ──── AWS

If one location has a fire/power outage: other location still works.
This is the AWS RECOMMENDED minimum for production.
```

### Level 4: Maximum Resiliency

```
On-prem DC1 ──── DX ──── Location A ──── AWS
On-prem DC1 ──── DX ──── Location B ──── AWS
On-prem DC2 ──── DX ──── Location C ──── AWS
On-prem DC2 ──── DX ──── Location D ──── AWS

4 connections, 4 locations, 2 data centers.
Survives: any single DC, location, or connection failure.
Cost: 4× DX ports. For critical financial systems.
```

```
AWS resiliency recommendations:
├── Dev/test: single connection + VPN backup
├── Production: dual connections, dual locations (Level 3)
├── Critical (payments): maximum resiliency (Level 4)
└── Always: VPN as backup regardless of DX redundancy
```

---

## LAG (Link Aggregation)

Bundle multiple DX connections into one logical connection for higher bandwidth:

```
Without LAG: 2 × 10G connections = 2 separate links (active/standby or ECMP)
With LAG:    2 × 10G bundled = 1 × 20G logical link (aggregated bandwidth)

LAG rules:
├── All connections must be same speed (can't mix 1G + 10G)
├── All must terminate at same DX location
├── Max 4 connections per LAG (4 × 100G = 400G max)
├── Uses LACP (Link Aggregation Control Protocol)
└── If one link in LAG fails: bandwidth reduces but connectivity continues
```

---

## MACsec Encryption

```
DX is private (doesn't traverse internet) but the fiber could be tapped.
MACsec encrypts at Layer 2 (wire-speed, no performance penalty).

Without MACsec: data in transit is unencrypted on the fiber
With MACsec:    AES-256 encryption on every frame at line rate

Availability:
├── 10 Gbps and 100 Gbps dedicated connections only
├── Not available on 1 Gbps or hosted connections
└── Supported at select DX locations

When to use:
├── Regulatory requirement (financial services, government)
├── Highly sensitive data in transit
└── Defense-in-depth (even though DX is private)
```

---

## DX Gateway + TGW

```
On-Prem → DX Connection → Transit VIF → DX Gateway → TGW → All VPCs

DX Gateway is a GLOBAL resource:
├── Not tied to any region
├── Can connect to TGWs in multiple regions (up to 3)
├── Single DX connection in us-east-1 → DX Gateway → TGW in eu-west-1
└── Enables: one physical connection serving multiple regions
```

```
Architecture:
                                    ┌── TGW us-east-1 (prod)
On-prem → DX → DX Gateway ────────├── TGW us-west-2 (DR)
                                    └── TGW eu-west-1 (EU)

One DX in Ashburn → DX Gateway → 3 regional TGWs
All VPCs across 3 regions reachable via one physical connection.
```

**Limits:**
```
├── 1 Transit VIF per DX connection to one DX Gateway
├── 1 DX Gateway can attach to up to 3 TGWs (in different regions)
├── 20 Transit VIFs per DX Gateway
├── Routes: max 200 prefixes advertised from AWS to on-prem per Transit VIF
└── BGP: configure allowed prefixes to control routing
```

---

## VPN as Backup to DX

```
Primary path:  On-prem → DX → DX Gateway → TGW (low latency, high bandwidth)
Backup path:   On-prem → VPN → TGW (higher latency, lower bandwidth, but always available)

Failover:
├── DX fails → BGP detects (seconds)
├── Routes withdraw from DX path
├── VPN path becomes preferred (already established, standby)
├── Traffic flows over VPN (~30 seconds failover)
└── When DX recovers: traffic moves back to DX (BGP prefers it)

How to make DX preferred over VPN:
├── BGP: set higher local-preference on DX routes
├── OR: use longer AS-path on VPN (less preferred)
└── Result: DX always wins when both are available
```

---

## Failover Behavior

```
BGP-based failover (automatic):
├── DX and VPN both advertise same routes (e.g., 10.0.0.0/8)
├── DX has shorter AS-path or higher local-pref → preferred
├── DX fails → BGP hold timer expires (default 90 sec, set to 10-30 for faster)
├── DX routes withdrawn → VPN routes become active
├── Failover time: 10-90 seconds depending on BGP timers
└── BFD (Bidirectional Forwarding Detection): sub-second failover if enabled

AWS side preference:
├── DX over VPN (always preferred when available)
├── Shortest AS-path wins
├── If equal: DX > static VPN > dynamic VPN (BGP)
```

---

## Cost

```
DX Connection (port fee - monthly):
├── 1 Gbps: ~$0.30/hr ($219/month)
├── 10 Gbps: ~$2.25/hr ($1,643/month)
├── 100 Gbps: ~$22.50/hr ($16,425/month)
└── Hosted connection (sub-1G via partner): varies

Data transfer OUT over DX (per GB, cheaper than internet):
├── $0.02/GB (vs $0.09/GB over internet)
└── Data transfer IN: free

DX Gateway: free (no charge for the gateway itself)
Transit VIF: no additional charge (included in DX port)

Example (production, dual-location):
├── 2 × 10 Gbps connections: 2 × $1,643 = $3,286/month
├── 10 TB/month data out: 10,000 × $0.02 = $200/month
├── VPN backup: $0.05/hr × 730 = $36.50/month
└── Total: ~$3,523/month
```

---

## Architecture Decisions

| Decision | Guidance |
|----------|----------|
| Private VIF vs Transit VIF | Transit VIF always (one VIF → TGW → all VPCs) |
| Redundancy level | Dual location minimum for production |
| LAG vs separate | LAG for bandwidth. Separate for redundancy. Don't LAG across locations. |
| MACsec | Yes for financial services / regulated. Not needed for general. |
| VPN backup | Always. Even with dual DX. VPN is cheap insurance. |
| BGP timers | Reduce hold timer to 10-30 sec. Enable BFD for sub-second. |
| DX Gateway: 1 or multiple? | One per organization usually enough (connects up to 3 TGWs) |

---

## Interview-Ready Talking Points

1. "Transit VIF over DX Gateway to TGW - one physical connection serves all VPCs across up to 3 regions. Private VIF is legacy (one VPC per VIF)."

2. "Production requires dual connections in dual DX locations. Single location = single point of failure that DX can't protect against."

3. "VPN as always-on backup. BGP failover in 10-30 seconds. DX preferred via shorter AS-path. If DX recovers, traffic moves back automatically."

4. "MACsec for financial services - wire-speed encryption with no performance penalty. Available on 10G and 100G dedicated connections."

5. "DX Gateway is global. One DX connection in Ashburn can reach TGWs in us-east-1, us-west-2, and eu-west-1 through a single DX Gateway."

6. "LAG for bandwidth aggregation at same location. For redundancy, keep connections at different locations (never LAG across locations)."

---

## References

- [Direct Connect User Guide](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html)
- [DX Resiliency Recommendations](https://docs.aws.amazon.com/directconnect/latest/UserGuide/resilency_toolkit.html)
- [DX + TGW](https://docs.aws.amazon.com/directconnect/latest/UserGuide/direct-connect-transit-gateways.html)
- [DX Gateway](https://docs.aws.amazon.com/directconnect/latest/UserGuide/direct-connect-gateways.html)
- [MACsec on DX](https://docs.aws.amazon.com/directconnect/latest/UserGuide/MACsec.html)
- [DX Pricing](https://aws.amazon.com/directconnect/pricing/)
- [DX + VPN Failover](https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/aws-direct-connect-vpn.html)
