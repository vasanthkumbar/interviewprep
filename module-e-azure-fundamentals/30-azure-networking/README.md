# Azure Networking

## AWS ↔ Azure Networking Mapping

| AWS | Azure | Notes |
|-----|-------|-------|
| VPC | VNet | Isolated network |
| Subnet | Subnet | IP range segment |
| Security Group | NSG (Network Security Group) | Stateful, attached to subnet OR NIC |
| NACL | (No direct equivalent) | NSG covers both |
| Transit Gateway | Azure Virtual WAN / Hub | Central hub networking |
| VPC Peering | VNet Peering | Direct connection (also not transitive) |
| Direct Connect | ExpressRoute | Dedicated private connection |
| NAT Gateway | NAT Gateway | Same concept |
| Route53 | Azure DNS | DNS management |
| ALB | Application Gateway | L7 load balancer |
| NLB | Azure Load Balancer | L4 load balancer |
| PrivateLink | Private Link | Same concept, same name! |
| VPC Endpoint | Private Endpoint | Access services privately |

## Key Architecture Differences

```
VNet peering IS transitive in Azure (with Virtual WAN hub)
├── AWS: A↔B and B↔C ≠ A↔C (NOT transitive)
├── Azure Virtual WAN: hub-spoke IS transitive through the hub
└── Azure Virtual Network Manager: can create mesh topologies

NSGs attach to subnet OR network interface (more flexible than AWS SGs)
├── AWS: SG on instance only. NACL on subnet.
├── Azure: NSG on either (or both). No separate NACL concept.

ExpressRoute ≈ Direct Connect but:
├── Supports multiple circuits per gateway (AWS: one TGW per DX attachment)
├── Global Reach: connect two ExpressRoute sites directly (bypass Azure)
└── FastPath: bypass gateway for VM traffic (lower latency)
```

## Key Interview Points

1. "VNet = VPC. NSG = SG + NACL combined. ExpressRoute = Direct Connect."
2. "Azure Virtual WAN provides transitive routing (AWS TGW does too, but peering doesn't)."
3. "Private Link/Endpoint is same concept on both clouds - private service access."
4. "Main difference: Azure NSG is more flexible (subnet or NIC level, not separate services)."
