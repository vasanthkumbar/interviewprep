# IPv6 & Dual-Stack - Quick Revision

## One-Liner
Dual-stack (IPv4 + IPv6 together). Never IPv6-only. Egress-only IGW for IPv6 outbound without inbound. Saves $3.65/month per public IPv4 avoided.

## Key Facts
- Dual-stack: both IPv4 and IPv6 on same VPC/subnet/instance
- Egress-only IGW: outbound IPv6 ✅, inbound IPv6 ❌ (free, like NAT for IPv6)
- AWS charges $0.005/hr per public IPv4 since Feb 2024
- TGW supports dual-stack natively
- Migration: add IPv6 to existing VPCs (non-disruptive), never big-bang

## Talking Points
1. "Dual-stack, not IPv6-only. Too many IPv4 dependencies still."
2. "Egress-only IGW for IPv6 private subnets - free, blocks inbound."
3. "IPv6 on new VPCs by default to reduce future migration."
