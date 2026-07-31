# Module B: AWS Networking (Foundation + Advanced)

## Overview

AWS networking at Principal Architect level. Covers VPC fundamentals through enterprise-grade patterns: centralized inspection, hybrid connectivity, PrivateLink at scale, and compliance-driven network segmentation.

**Heavily tested in interviews.** Insiders confirmed "a lot of network related stuff."

---

## Topics

### Foundation

| # | Topic | Status |
|---|-------|--------|
| 9 | [VPC Architecture](09-vpc-architecture/README.md) | ✅ |
| 10 | [Security Groups vs NACLs](10-security-groups-nacls/README.md) | ✅ |
| 11 | [VPC Peering](11-vpc-peering/README.md) | ✅ |
| 12 | [Elastic Load Balancing](12-elastic-load-balancing/README.md) | ✅ |
| 13 | [Route 53 Basics](13-route53-basics/README.md) | ✅ |

### Advanced (Principal Architect Level)

| # | Topic | Status |
|---|-------|--------|
| 14 | [Transit Gateway at Scale](14-transit-gateway-at-scale/README.md) | ✅ |
| 15 | [Centralized Network Inspection](15-centralized-network-inspection/README.md) | ✅ |
| 16 | [PrivateLink & VPC Endpoints](16-privatelink-vpc-endpoints/README.md) | ✅ |
| 17 | [Direct Connect Advanced](17-direct-connect-advanced/README.md) | ✅ |
| 18 | [Centralized Egress & Ingress](18-centralized-egress-ingress/README.md) | ✅ |
| 19 | [Hybrid DNS Architecture](19-hybrid-dns-architecture/README.md) | ✅ |
| 20 | [Network Segmentation for Compliance](20-network-segmentation-compliance/README.md) | ✅ |
| 21 | [DDoS Protection & Edge Security](21-ddos-edge-security/README.md) | ✅ |
| 22 | [IPv6 & Dual-Stack](22-ipv6-dual-stack/README.md) | ✅ |
| 23 | [Traffic Analysis & Troubleshooting](23-traffic-analysis-troubleshooting/README.md) | ✅ |
| 24 | [Service Mesh & East-West Traffic](24-service-mesh-east-west/README.md) | ✅ |

---

## Enterprise Architecture Patterns

| Pattern | Components | When |
|---------|-----------|------|
| Hub-and-spoke with inspection | TGW + Network Firewall + inspection VPC | All enterprise production |
| Centralized egress | Shared NAT/proxy VPC + TGW routing | Cost optimization, URL filtering |
| Centralized ingress | Shared ALB + WAF + CloudFront | Consistent security perimeter |
| PrivateLink service mesh | Producer/consumer VPCs | Cross-account APIs without TGW |
| Hybrid with Direct Connect | DX + TGW + VPN backup | On-prem to cloud connectivity |
| Compliance segmentation | TGW route table isolation + Network Firewall | PCI, HIPAA boundaries |
| Global active-active | TGW inter-region peering + Global Accelerator | Multi-region failover |
| Centralized DNS | Route53 Resolver + RAM shared rules | Consistent name resolution |
