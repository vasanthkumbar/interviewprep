# Topic 19: Hybrid DNS Architecture

## Table of Contents
- [What It Is](#what-it-is)
- [The Problem](#the-problem)
- [Route53 Resolver](#route53-resolver-endpoints)
- [Architecture Pattern](#enterprise-hybrid-dns-architecture)
- [Split-Horizon DNS](#split-horizon-dns)
- [Cross-Account DNS](#cross-account-dns-sharing)
- [Architecture Decisions](#architecture-decisions)
- [Interview Talking Points](#interview-ready-talking-points)
- [References](#references)

---

## What It Is

Hybrid DNS ensures name resolution works between on-premises and AWS. Servers on-prem can resolve AWS private hostnames. Servers in AWS can resolve on-prem hostnames.

---

## The Problem

```
Without hybrid DNS:

On-prem server wants: payments-db.internal.company.com (in AWS private hosted zone)
├── Asks on-prem DNS server
├── On-prem DNS: "I don't know this. Try the internet."
├── Internet DNS: "No public record for this."
└── FAILS. Can't resolve.

AWS Lambda wants: legacy-mainframe.corp.company.com (on-prem DNS only)
├── Asks VPC resolver (AmazonProvidedDNS)
├── VPC resolver: "Not in Route53. Try public DNS."
├── Public DNS: "No record."
└── FAILS. Can't resolve.
```

---

## Route53 Resolver Endpoints

Two types of endpoints that bridge on-prem and AWS DNS:

```
INBOUND ENDPOINT:
├── On-prem DNS → forwards queries TO AWS
├── "Hey AWS, resolve this AWS private hostname for me"
├── Creates ENIs in your VPC (gets private IPs)
├── On-prem DNS configured with conditional forwarder → these IPs
└── Example: on-prem asks for "rds-payments.us-east-1.rds.amazonaws.com"
             → forwarded to inbound endpoint → resolved from VPC DNS

OUTBOUND ENDPOINT:
├── AWS VPC → forwards queries TO on-prem
├── "Hey on-prem DNS, resolve this corporate hostname for me"
├── Creates ENIs in your VPC (sends queries from these)
├── Configured with Resolver Rules: "*.corp.company.com → forward to 172.16.1.10"
└── Example: Lambda asks for "legacy-mainframe.corp.company.com"
             → outbound endpoint → forwarded to on-prem DNS → resolved
```

```
On-Premises                              AWS VPC
┌──────────────────┐                    ┌──────────────────────────────┐
│                  │                    │                              │
│  Corp DNS        │                    │  Route53 Resolver            │
│  172.16.1.10     │                    │                              │
│                  │   ←── Outbound ────│  Outbound Endpoint           │
│  (resolves       │   Endpoint sends   │  (sends queries to on-prem)  │
│   *.corp.company │   queries here     │                              │
│   .com)          │                    │                              │
│                  │                    │                              │
│                  │── Inbound ────→    │  Inbound Endpoint            │
│  Conditional     │   Endpoint         │  (receives queries from      │
│  forwarder:      │   receives these   │   on-prem)                   │
│  *.internal      │                    │                              │
│  .company.com    │                    │  Route53 Private Hosted Zone │
│  → 10.0.0.5     │                    │  internal.company.com        │
│    (inbound ENI) │                    │                              │
└──────────────────┘                    └──────────────────────────────┘
```

---

## Enterprise Hybrid DNS Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│  Network Hub Account (owns DNS infrastructure)                       │
│                                                                       │
│  Route53 Private Hosted Zones:                                       │
│  ├── internal.company.com (shared to all accounts via RAM)          │
│  ├── aws.company.com                                                 │
│  └── Per-app zones (payments.internal.company.com)                  │
│                                                                       │
│  Resolver Endpoints (in Shared Services VPC):                        │
│  ├── Inbound: 10.0.1.5, 10.0.2.5 (on-prem forwards here)         │
│  └── Outbound: 10.0.1.6, 10.0.2.6 (sends to on-prem DNS)         │
│                                                                       │
│  Resolver Rules (shared via RAM to all accounts):                    │
│  ├── *.corp.company.com → 172.16.1.10, 172.16.1.11 (on-prem DNS)  │
│  ├── *.legacy.internal → 172.16.1.10 (on-prem legacy systems)     │
│  └── All others → default VPC resolver (Route53)                    │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
         │ (shared via RAM)
         ▼
┌─────────────────────────────┐
│  Workload Account VPCs       │
│                              │
│  VPC uses shared resolver    │
│  rules automatically:        │
│  ├── *.corp.company.com      │
│  │   → forwards to on-prem   │
│  ├── *.internal.company.com  │
│  │   → resolves from Route53 │
│  └── everything else         │
│      → public DNS            │
└─────────────────────────────┘
```

---

## Split-Horizon DNS

Same domain name resolves differently depending on WHERE you ask from:

```
api.company.com:
├── Asked from internet: → 52.1.2.3 (public ALB IP)
├── Asked from inside VPC: → 10.1.0.50 (private ALB IP)
└── Asked from on-prem: → 10.1.0.50 (private, via inbound endpoint)

Implementation:
├── Public hosted zone: api.company.com → 52.1.2.3 (public DNS)
├── Private hosted zone: api.company.com → 10.1.0.50 (VPC DNS)
└── Private zone takes precedence INSIDE the VPC
    External users see public. Internal users see private.
```

---

## Cross-Account DNS Sharing

```
Options:

1. RAM sharing of Private Hosted Zones:
   ├── Network account creates zone
   ├── Shares via RAM to workload accounts
   ├── VPCs in workload accounts associate with shared zone
   └── Simple but: zone owner manages all records

2. RAM sharing of Resolver Rules:
   ├── Network account creates rules (*.corp → on-prem DNS)
   ├── Shares rules via RAM to org
   ├── All VPCs automatically use shared rules
   └── Best for: forwarding rules (on-prem resolution)

3. Subdomain delegation:
   ├── Parent zone: internal.company.com (network account)
   ├── Delegated: payments.internal.company.com (payments account)
   ├── Each team manages their own records under their subdomain
   └── Best for: team autonomy with central parent zone
```

---

## Architecture Decisions

| Decision | Guidance |
|----------|----------|
| Where to put endpoints | Shared Services VPC in Network Hub account |
| Share zones or delegate | Delegate subdomains for team autonomy. Share parent for consistency. |
| Resolver rules | Share via RAM at org level (automatic for all accounts) |
| Split-horizon | Use for APIs that are both public and internal |
| Private zone association | Associate to every VPC that needs resolution (via RAM share) |
| On-prem forwarders | Point to inbound endpoint IPs (provide 2 for HA) |

---

## Interview-Ready Talking Points

1. "Inbound endpoint: on-prem resolves AWS private names. Outbound endpoint: AWS resolves on-prem names. Both in the shared services VPC."

2. "Resolver rules shared via RAM to entire org. Every VPC automatically knows: *.corp.company.com → forward to on-prem DNS."

3. "Split-horizon: same hostname resolves to public IP externally, private IP internally. Private hosted zone takes precedence inside VPC."

4. "Subdomain delegation gives teams autonomy: payments team manages payments.internal.company.com records. Network team owns the parent zone."

5. "Centralize DNS infrastructure in network hub account. Share via RAM. Workload teams never need to manage resolver endpoints or forwarder rules."

---

## References

- [Route53 Resolver](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver.html)
- [Resolver Rules](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-rules-managing.html)
- [Private Hosted Zones](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-private.html)
- [Hybrid DNS (AWS Blog)](https://aws.amazon.com/blogs/networking-and-content-delivery/centralized-dns-management-of-hybrid-cloud-with-amazon-route-53-and-aws-transit-gateway/)
- [Sharing Resolver Rules via RAM](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-rules-managing-sharing.html)
