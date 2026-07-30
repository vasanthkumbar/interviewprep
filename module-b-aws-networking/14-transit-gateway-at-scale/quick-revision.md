# Transit Gateway - Quick Revision

> Last-minute refresher before interview.

## One-Liner

TGW = regional hub connecting VPCs, VPNs, DX. Route tables segment traffic. No route = no connectivity.

## Must-Remember

- Attachment = plugged in. Association = what I reach. Propagation = who finds me.
- For A→B: B must propagate to A's route table. Both directions = both propagate.
- Dedicated /28 TGW subnets per AZ (never use workload subnets)
- Inter-region peering: static routes only, no auto-propagation
- Transit VIF for DX (not Private VIF) - one DX reaches all VPCs
- Peering is NOT transitive across 3+ TGWs
- 5,000 attachments per TGW, 20 RTs, 10,000 routes per RT
- Cost: $0.05/hr per attachment + $0.02/GB processed

## Route Table Pattern

```
RT-Prod:     prod routes + shared + on-prem + egress
RT-Dev:      dev routes + shared + egress (no on-prem)
RT-PCI:      PCI only (isolated)
RT-3rdParty: vendors (minimal reach)
RT-Firewall: all routes (forwards after inspection)
RT-Shared:   all routes (reachable from everywhere)
```

## Key Decisions

| Question | Answer |
|----------|--------|
| TGW vs Peering? | TGW for 5+ VPCs |
| TGW vs VPC sharing? | TGW for isolation, VPC sharing for same-trust high-traffic |
| How many RTs? | 5-6 for enterprise (not 1, not 15) |
| Inspection? | Spokes route to firewall VPC, firewall has own RT back to spokes |
| DX connection? | Transit VIF → TGW (one DX serves all) |

## Centralized Inspection Flow

```
Spoke → TGW (RT-Spoke: 0.0.0.0/0 → Firewall) → Firewall inspects
     → TGW (RT-Firewall: spoke CIDRs → spoke attachments) → Destination
```

## Talking Points

1. "Route tables ARE the isolation - not separate TGWs"
2. "Association = reach, Propagation = reachability"
3. "Centralized inspection via route tables forcing traffic through firewall VPC"
4. "Transit VIF on DX = one connection serves entire org"
5. "VPC sharing within trust boundary, TGW between trust boundaries"
