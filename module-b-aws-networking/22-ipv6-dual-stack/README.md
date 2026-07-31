# Topic 22: IPv6 & Dual-Stack

## Table of Contents
- [Why IPv6](#why-ipv6)
- [Dual-Stack VPC](#dual-stack-vpc)
- [Egress-Only Internet Gateway](#egress-only-internet-gateway)
- [IPv6 with TGW](#ipv6-with-tgw)
- [Migration Strategy](#migration-strategy)
- [Architecture Decisions](#architecture-decisions)
- [Interview Talking Points](#interview-ready-talking-points)

---

## Why IPv6

```
IPv4 problem: 4.3 billion addresses, running out (exhausted in most regions)
├── AWS charges for public IPv4: $0.005/hr per IP ($3.65/month) since Feb 2024
├── NAT Gateways needed for private IPv4 to reach internet
└── CIDR planning is complex (non-overlapping ranges)

IPv6 solution: 340 undecillion addresses (effectively unlimited)
├── No NAT needed (every resource can have a globally routable address)
├── No CIDR overlap issues (addresses are globally unique)
├── Simpler routing (no NAT translation)
└── AWS provides /56 per VPC (4 quadrillion addresses per VPC)
```

---

## Dual-Stack VPC

Run IPv4 AND IPv6 simultaneously. Don't go IPv6-only (breaks too many things).

```
Dual-stack VPC:
├── VPC CIDR: 10.1.0.0/20 (IPv4) + 2600:1f00::/56 (IPv6)
├── Subnets: have both IPv4 and IPv6 ranges
├── Instances: get both IPv4 private + IPv6 global address
├── Route tables: have routes for both 0.0.0.0/0 and ::/0
└── Security groups: rules for both IPv4 and IPv6 CIDRs
```

---

## Egress-Only Internet Gateway

```
Problem: IPv6 addresses are globally routable (no NAT hiding them)
         You want instances to REACH internet but not be REACHED from internet

Solution: Egress-Only IGW
├── Allows outbound IPv6 traffic to internet ✅
├── Blocks inbound IPv6 traffic from internet ❌
├── Like NAT Gateway but for IPv6 (and FREE)
└── Stateful: responses to outbound requests come back fine
```

---

## IPv6 with TGW

```
TGW supports dual-stack:
├── VPC attachments carry both IPv4 and IPv6 traffic
├── Route tables can have both IPv4 and IPv6 routes
├── Peering supports IPv6
└── No additional cost for IPv6 on TGW
```

---

## Migration Strategy

```
Phase 1: Enable dual-stack on new VPCs (don't touch existing)
Phase 2: Add IPv6 CIDRs to existing VPCs (non-disruptive)
Phase 3: Update security groups to include IPv6 rules
Phase 4: Update applications to support IPv6 (listen on ::)
Phase 5: Gradually shift traffic to IPv6 (DNS AAAA records)
Phase 6: (Future) Consider IPv6-only for new workloads

Never: big-bang IPv4 → IPv6 migration. Always dual-stack transition.
```

---

## Architecture Decisions

| Decision | Guidance |
|----------|----------|
| IPv6-only or dual-stack? | Dual-stack (too many things still IPv4-only) |
| When to start? | New VPCs: enable IPv6 by default. Existing: add when needed. |
| Public IPv4 cost mitigation? | IPv6 for internet-facing where possible (saves $3.65/IP/month) |
| Security? | Egress-only IGW for private subnets. Security groups must cover IPv6. |

---

## Interview-Ready Talking Points

1. "Dual-stack, not IPv6-only. Too many dependencies still IPv4. But we add IPv6 to new VPCs by default to reduce future migration effort."

2. "Egress-only Internet Gateway for IPv6: outbound works, inbound blocked. Like NAT but free."

3. "Since AWS charges $0.005/hr per public IPv4, IPv6 reduces cost for internet-facing workloads that can support it."

4. "TGW handles dual-stack natively - no additional configuration needed beyond adding IPv6 routes."

---

## References

- [IPv6 on AWS](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-migrate-ipv6.html)
- [Egress-Only IGW](https://docs.aws.amazon.com/vpc/latest/userguide/egress-only-internet-gateway.html)
- [IPv4 Public IP Pricing](https://aws.amazon.com/blogs/aws/new-aws-public-ipv4-address-charge-public-ip-insights/)
