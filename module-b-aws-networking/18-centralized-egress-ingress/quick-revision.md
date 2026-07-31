# Centralized Egress & Ingress - Quick Revision

## One-Liner

Centralize NAT (egress) and ALB (ingress) in dedicated VPCs. Saves cost, enables consistent security, one place to monitor all traffic.

## Key Facts

- Egress: all spokes route 0.0.0.0/0 → TGW → Egress VPC → NAT → internet
- Ingress: internet → CloudFront → ALB (Ingress VPC) + WAF → TGW → app VPC
- Cost: 50 accounts × 3 NAT = $4,800/month vs centralized 3 NAT = $96/month
- Trade-off: TGW processing $0.02/GB added. Break-even ~100TB/month.
- Separate egress and ingress VPCs (different concerns)
- For regulated: spoke → firewall → egress (inspection before internet)
- App VPCs: fully private (no IGW, no NAT, no public subnets)

## Talking Points
1. "One NAT VPC instead of 50. $4K/month savings."
2. "One ALB + WAF = consistent security perimeter for all inbound."
3. "Spoke VPCs are fully private. All internet access via centralized path."
4. "Inspection before egress for regulated (firewall sees everything going out)."
5. "Separate ingress/egress VPCs. Different route tables, cleaner design."
