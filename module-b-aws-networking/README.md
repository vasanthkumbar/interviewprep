# Module B: AWS Networking (Foundation + Advanced)

## Overview

AWS networking at Principal Architect level. Covers VPC fundamentals through enterprise-grade patterns: centralized inspection, hybrid connectivity, PrivateLink at scale, and compliance-driven network segmentation.

**This is heavily tested in the interview.** Insiders confirmed "a lot of network related stuff."

---

## Topics

### Foundation (Know Cold)

| # | Topic | Status |
|---|-------|--------|
| 9 | VPC Architecture - subnets, route tables, internet/NAT gateways, CIDR planning | 🔲 |
| 10 | Security Groups vs NACLs - stateful vs stateless, rule evaluation, layered security | 🔲 |
| 11 | VPC Peering - use cases, limitations (no transitive), cross-region peering | 🔲 |
| 12 | Elastic Load Balancing - ALB vs NLB vs GWLB, target groups, cross-zone, sticky sessions | 🔲 |
| 13 | Route 53 Basics - hosted zones, record types, routing policies (failover, latency, weighted, geolocation) | 🔲 |

### Advanced (Principal Architect Level)

| # | Topic | Status |
|---|-------|--------|
| 14 | Transit Gateway at Scale - multi-account hub-and-spoke, route tables, segmentation, inter-region peering, routing domains | 🔲 |
| 15 | Centralized Network Inspection - AWS Network Firewall, inspection VPC architecture, TGW routing for forced inspection | 🔲 |
| 16 | PrivateLink & VPC Endpoints at Scale - interface vs gateway, endpoint policies, cross-account service exposure, when PrivateLink vs TGW | 🔲 |
| 17 | Direct Connect Advanced - VIFs (private/public/transit), LAGs, redundancy patterns (single/dual/high resiliency), MACsec encryption, failover to VPN | 🔲 |
| 18 | Centralized Internet Egress & Ingress - NAT in shared VPC, centralized proxies, shared ALB for multiple accounts | 🔲 |
| 19 | Hybrid DNS Architecture - Route53 Resolver (inbound/outbound), split-horizon DNS, cross-account resolution, forwarding rules | 🔲 |
| 20 | Network Segmentation for Compliance - PCI/HIPAA isolation via TGW route tables, Network Firewall policies per domain, microsegmentation | 🔲 |
| 21 | DDoS Protection & Edge Security - Shield Advanced, WAF rules, CloudFront as security layer, rate limiting | 🔲 |
| 22 | IPv6 & Dual-Stack - migration strategy, egress-only IGW, dual-stack VPCs, IPv6 with TGW | 🔲 |
| 23 | Traffic Analysis & Troubleshooting - VPC Flow Logs, Traffic Mirroring, Reachability Analyzer, Network Access Analyzer | 🔲 |
| 24 | Service Mesh & East-West Traffic - App Mesh, service discovery (Cloud Map), cross-VPC service communication patterns | 🔲 |

---

## Enterprise Architecture Patterns (How It All Connects)

| Pattern | Components | When |
|---------|-----------|------|
| Hub-and-spoke with inspection | TGW + Network Firewall + inspection VPC | All enterprise production traffic |
| Centralized egress | Shared NAT/proxy VPC + TGW routing | Cost optimization, URL filtering |
| PrivateLink service mesh | Producer/consumer VPCs + endpoint services | Cross-account APIs without TGW |
| Hybrid with Direct Connect | DX + TGW + VPN backup | On-prem to cloud connectivity |
| Compliance segmentation | TGW route table isolation + Network Firewall | PCI, HIPAA network boundaries |
| Global active-active | TGW inter-region peering + Global Accelerator | Multi-region failover |
| Centralized DNS | Route53 Resolver + RAM shared rules | Consistent name resolution |

---

## Key Diagrams to Know (Whiteboard-Ready)

1. **Hub-and-spoke with inspection VPC** (TGW routes all traffic through firewall)
2. **Direct Connect dual redundancy** (2 locations, 2 connections each)
3. **PrivateLink cross-account** (producer exposes NLB, consumer creates endpoint)
4. **Centralized egress** (spoke VPCs → TGW → egress VPC → NAT/proxy → internet)
5. **Hybrid DNS** (on-prem ↔ Route53 Resolver endpoints ↔ private hosted zones)
