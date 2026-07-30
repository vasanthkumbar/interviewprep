# Topic 14: Transit Gateway at Scale

## Table of Contents
- [What It Is](#what-it-is)
- [Core Concepts](#core-concepts)
- [Attachment, Association, Propagation](#attachment-association-propagation)
- [Enterprise Hub-and-Spoke](#enterprise-architecture)
- [TGW Subnet Design](#tgw-subnet-design)
- [Inter-Region Peering](#inter-region-peering)
- [TGW with Direct Connect](#tgw-with-direct-connect)
- [Centralized Inspection](#centralized-inspection)
- [TGW Sharing vs VPC Sharing](#tgw-sharing-vs-vpc-sharing)
- [Scaling & Cost](#scaling--cost)
- [Troubleshooting](#troubleshooting)
- [Architecture Decisions](#architecture-decisions)
- [Interview Talking Points](#interview-ready-talking-points)
- [References](#references)

---

## What It Is

Regional network hub connecting VPCs, VPNs, Direct Connect. Replaces VPC peering mesh.

```
Without TGW: 50 VPCs = 1,225 peering connections. Peering is NOT transitive.
With TGW:    50 VPCs = 50 attachments. Transitive routing built in.
```

---

## Core Concepts

| Concept | What It Does |
|---------|-------------|
| Attachment | Physical connection to TGW (VPC, VPN, DX Gateway, Peering) |
| Route Table | Controls routing. Multiple RTs = segmentation |
| Association | Which RT an attachment USES (what it can reach) |
| Propagation | Which RTs an attachment ADVERTISES to (who can find it) |

---

## Attachment, Association, Propagation

```
ATTACHMENT:   "I'm plugged in"
ASSOCIATION:  "What can I REACH?" (which route table I read)
PROPAGATION:  "Who can FIND me?" (which route tables have my address)
```

### Worked Example

```
VPC-Orders, VPC-Warehouse, VPC-Finance
Rule: Orders talks to both. Warehouse ↔ Finance must never talk.

RT-Orders:     routes to Warehouse + Finance
RT-Warehouse:  route to Orders only
RT-Finance:    route to Orders only

Orders → Warehouse ✅    Warehouse → Finance ❌
Orders → Finance ✅      Finance → Warehouse ❌
```

### Key Rule

```
For A to reach B:  B must propagate to the RT that A is associated to.
For B to reach A:  A must propagate to the RT that B is associated to.
```

### Propagation vs Static Routes

- Propagation: auto-advertises routes. Use for standard VPC-to-VPC. Scales.
- Static: manual. Use for default routes (0.0.0.0/0), blackholes, peering (peering doesn't auto-propagate).

---

## Enterprise Architecture

```
TGW (Network Hub Account, shared via RAM)
├── RT-Prod:      prod VPC routes + shared svcs + on-prem + egress
├── RT-Dev:       dev routes + shared svcs + egress (no on-prem)
├── RT-PCI:       PCI only + PCI on-prem (isolated)
├── RT-3rdParty:  vendor VPCs + limited reach
├── RT-Shared:    all routes (shared services reaches everything)
└── RT-Firewall:  all spoke routes (forwards after inspection)
```

Why share one TGW with separate RTs instead of separate TGWs?
Because all VPCs need shared services, DNS, internet exit, on-prem. RTs control which EXITS each group can take.

---

## TGW Subnet Design

```
Always dedicated /28 subnets per AZ for TGW ENIs.
├── Avoids NACL conflicts (TGW subnet = allow all)
├── Avoids routing loops
├── /28 enough (1 IP per AZ used)
└── Never use workload subnets for TGW
```

---

## Inter-Region Peering

```
TGW-East ◄── peering (encrypted, AWS backbone) ──► TGW-West

Rules:
├── NOT transitive across 3+ TGWs
├── Static routes only (no propagation across peering)
├── Must manually add routes pointing to peer attachment
└── $0.02/GB cross-region
```

---

## TGW with Direct Connect

```
On-Prem → DX → DX Gateway → Transit VIF → TGW → all VPCs

Transit VIF (use this): one DX → TGW → reaches all VPCs
Private VIF (legacy): one DX → one VPC only (don't use for multi-account)
```

---

## Centralized Inspection

All traffic forced through a firewall VPC before reaching destination.

```
North-South: traffic entering/leaving your network (internet)
East-West:   traffic moving between VPCs (internal lateral)

Both pass through firewall:
  Spoke VPC → TGW → Firewall VPC (inspects) → TGW → Destination

How it works with route tables:
├── Spoke RT: default route → Firewall VPC (everything goes to firewall)
├── Firewall RT: specific routes → each spoke (forwards after inspect)
└── Separate RTs prevent routing loops

What firewall checks:
├── Known-bad IPs, domains, malware signatures
├── Unauthorized ports/protocols
├── Data exfiltration patterns
└── Policy violations (vendor accessing wrong system)
```

---

## TGW Sharing vs VPC Sharing

| Factor | TGW Sharing | VPC Sharing |
|--------|-------------|-------------|
| Isolation | Full (separate VPCs) | Shared network |
| Latency | +100-500μs | ~0 (same VPC) |
| Data cost | $0.02/GB | Free |
| Compliance | ✅ PCI/HIPAA | ❌ Weak isolation |
| Control | Each account owns VPC | Only owner controls routes |

```
Same team, high traffic, same trust → VPC Sharing
Different teams, compliance boundary → TGW Sharing
Use BOTH: VPC sharing within a domain, TGW between domains
```

---

## Scaling & Cost

| Limit | Value |
|-------|-------|
| Attachments per TGW | 5,000 |
| Route tables per TGW | 20 |
| Routes per RT | 10,000 |
| VPC attachment bandwidth | 50 Gbps burst |

```
Cost:
├── Per attachment: $0.05/hr ($36.50/month)
├── Data processing: $0.02/GB
├── 50 accounts: ~$1,825/month attachments + data
└── TGW itself: no hourly charge
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Can't reach another VPC | Check: association, propagation, VPC route table → TGW |
| Cross-region broken | Add static route to peering attachment |
| Traffic black-holed | Attachment associated to wrong RT |
| Asymmetric routing | Both sides need TGW routes |
| High latency | Expected if firewall inspection in path |

---

## Architecture Decisions

| Decision | Guidance |
|----------|----------|
| TGW vs Peering | TGW for 5+ VPCs. Peering for 2-3 high-bandwidth pairs |
| One RT vs many | Always multiple for enterprise |
| TGW subnets | Always dedicated /28 |
| Inter-region | Peer + static routes. No auto-propagation. |
| Inspection | Force all cross-boundary traffic through firewall VPC |
| Shared services | Propagate shared VPC to ALL RTs |

---

## Interview-Ready Talking Points

1. "TGW is the enterprise network hub. Route tables provide segmentation - no route means no connectivity, even on the same TGW."

2. "Association determines what you can REACH. Propagation determines who can FIND you. Both needed for bidirectional communication."

3. "Dedicated /28 TGW subnets in every VPC - separates TGW ENIs from workload traffic, prevents NACL conflicts and routing loops."

4. "For centralized inspection, spokes route everything to the firewall VPC. Firewall has its own RT with direct routes to destinations - prevents loops."

5. "I use TGW sharing for isolation between trust boundaries, VPC sharing for tightly coupled same-domain services. Both via RAM."

6. "Transit VIF on Direct Connect is the enterprise choice - one DX connection reaches all VPCs through TGW. Private VIF is legacy (one VPC per VIF)."

7. "Inter-region peering has no auto-propagation by design - you must explicitly add static routes. This prevents accidental cross-region routing."

8. "Cost optimization: not every account needs TGW attachment. VPC sharing for high-traffic clusters reduces attachment count and eliminates $0.02/GB processing."

9. "The shared TGW pattern works because route tables are the isolation - not separate TGWs. One TGW with 6 RTs is simpler than 6 separate TGWs."

10. "Vendors get their own RT with minimal routes. Even if a vendor VPC is compromised, the RT limits blast radius to only the systems they're explicitly allowed to reach."

---

## References

- [TGW Documentation](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)
- [TGW Route Tables](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-route-tables.html)
- [TGW Peering](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-peering.html)
- [TGW + Direct Connect](https://docs.aws.amazon.com/directconnect/latest/UserGuide/direct-connect-transit-gateways.html)
- [TGW Quotas](https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-quotas.html)
