# Topic 11: VPC Peering

## What It Is

Direct network connection between two VPCs. Traffic stays on AWS backbone (private).

```
VPC-A ←── VPC Peering ──→ VPC-B

Key properties:
├── NOT transitive (A↔B and B↔C does NOT mean A↔C)
├── CIDRs cannot overlap
├── No bandwidth limit (unlike TGW's 50Gbps burst)
├── No per-GB data processing fee (unlike TGW's $0.02/GB)
├── Cross-region supported ($0.01/GB cross-region transfer)
├── Cross-account supported
└── No single point of failure (no hub/router in the path)
```

## When to Use (vs TGW)

| Scenario | Peering | TGW |
|----------|---------|-----|
| 2-3 VPCs, high bandwidth | ✅ (free, no limit) | Overkill |
| 5+ VPCs | Unmanageable (mesh) | ✅ (hub) |
| Transitive routing needed | ❌ (not supported) | ✅ |
| Cost-sensitive, high traffic | ✅ ($0 processing) | $0.02/GB adds up |
| Need inspection between VPCs | ❌ (no firewall insertion) | ✅ (route through firewall) |
| Overlapping CIDRs | ❌ (can't peer) | ❌ (can't route) → use PrivateLink |

## Limitations

```
├── Not transitive: must create explicit peering for every pair
├── No edge-to-edge routing: can't route through VPC-A to reach VPC-A's IGW/NAT
├── Max 125 peering connections per VPC
├── CIDRs must not overlap (even partial overlap blocked)
└── No bandwidth throttle but no QoS either
```

## Key Points for Interview

1. "Peering for 2-3 VPCs needing high bandwidth with no processing cost. TGW for 5+ VPCs."
2. "Not transitive - biggest limitation. A↔B and B↔C doesn't give A↔C."
3. "No data processing fee makes peering cheaper for high-traffic pairs even when TGW exists."
4. "Use BOTH: TGW for general connectivity + peering between specific high-bandwidth pairs (bypass TGW cost)."
