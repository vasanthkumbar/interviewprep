# Centralized Network Inspection - Quick Revision

> Last-minute refresher.

## One-Liner

AWS Network Firewall in a dedicated VPC. TGW route tables force all traffic through it. Two RTs prevent loops: spokes route TO firewall, firewall routes TO destinations directly.

## Must-Remember

- Stateless: per-packet, fast, no connection tracking. Use for quick IP/port filter.
- Stateful: connection-aware, deep. Use for domain filtering, IPS, protocol inspection.
- Order: stateless first → forward to stateful → stateful decides.
- Domain allow-list: most impactful rule for egress security.
- Default action for PCI: deny-all (allow only what's explicit).
- No-loop trick: RT-Spokes → firewall. RT-Firewall → destinations directly.
- Cost: ~$288/month per AZ + $0.065/GB. 3 AZs + 5TB = ~$1,189/month.
- Separate inspection VPCs per environment (prod ≠ nonprod).
- Deploy new rules as ALERT first, switch to DROP after validation.

## Traffic Flow
```
Spoke → TGW (RT-Spoke: 0.0.0.0/0 → Firewall) → Firewall inspects
     → TGW (RT-Firewall: specific CIDR → destination) → Destination
```

## Three Inspection Models
- East-West only: VPC↔VPC (prevent lateral movement)
- North-South only: internet (domain filtering, DLP)
- All traffic: both (regulated environments)

## Talking Points
1. "Two-RT pattern prevents loops: spokes → firewall, firewall → destinations"
2. "Domain allow-listing prevents exfiltration without deep packet inspection"
3. "Alert-first, then DROP after 7 days validation"
4. "Deny-all default for PCI. Allow-all with deny for general workloads."
5. "AWS NF over Palo Alto unless existing rule library must be preserved"
