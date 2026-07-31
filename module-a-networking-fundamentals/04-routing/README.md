# Routing

## How Routing Works

```
Every packet has: source IP + destination IP
Router looks at destination → checks route table → forwards to next hop

Route table entry:
├── Destination (CIDR): where is the packet going?
├── Next hop (target): where should I send it?
└── Longest prefix match: most specific route wins

Example:
├── 10.0.0.0/8 → TGW (general internal traffic)
├── 10.1.0.0/20 → local (same VPC, direct)
├── 0.0.0.0/0 → NAT Gateway (everything else → internet)
│
│ Packet to 10.1.5.10:
│ ├── Matches 10.0.0.0/8 (/8 = less specific)
│ ├── Matches 10.1.0.0/20 (/20 = MORE specific) ← WINS (longest prefix)
│ └── Routed locally (within VPC)
```

## BGP (Border Gateway Protocol)

```
What: routing protocol used between organizations/networks
Where: Direct Connect, VPN (dynamic routing), internet backbone
How: exchanges route advertisements ("I can reach 10.1.0.0/16 through me")

Key concepts:
├── AS (Autonomous System): your network's identity (number like AS65000)
├── eBGP: between different organizations (DX ↔ AWS)
├── iBGP: within same organization (internal)
├── Route advertisement: "I'm announcing these CIDRs"
├── AS-path: how many hops (shorter = preferred)
└── Local preference: override to prefer one path over another

AWS usage:
├── DX uses BGP to exchange routes with your on-prem
├── VPN can use BGP (dynamic) or static routes
├── TGW propagation is like internal route advertisement
└── Failover: BGP detects path failure, withdraws route, traffic shifts
```

## Key Interview Points

1. "Longest prefix match: most specific route wins. /24 beats /16 beats /8."
2. "BGP on DX for dynamic routing. Enables automatic failover when path fails."
3. "AWS route tables: local route (VPC internal) always takes priority."
4. "0.0.0.0/0 = default route (catch-all for anything without a more specific match)."
