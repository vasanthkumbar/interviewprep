# Advanced Networking Terms - Complete Reference

---

## North-South vs East-West Traffic

```
North-South: traffic going IN or OUT of your network (crossing boundary)
├── NORTH (inbound): internet → your apps (via ALB, CloudFront)
├── SOUTH (outbound): your apps → internet (via NAT, egress VPC)

East-West: traffic between services INSIDE your network (lateral)
├── Service-A calls Service-B (both in AWS)
├── VPC-A talks to VPC-B (via TGW)
├── Pod-A calls Pod-B (within cluster)
├── Inspected by: Network Firewall (centralized inspection VPC)
```

---

## AWS VPC Lattice

```
What: L7 service-to-service networking across VPCs with IAM auth
Solves: per-service access without TGW complexity or PrivateLink plumbing

Without Lattice (TGW):
├── Full VPC connectivity (over-permissive, need SGs to restrict)
├── $36.50/month per attachment + $0.02/GB
├── No per-service auth (network-based only)

Without Lattice (PrivateLink):
├── Precise but complex (NLB + endpoint service + endpoint per consumer)
├── One-directional, setup per service per consumer
├── Doesn't scale easily for 20+ services

With Lattice:
├── Define service → create service network → associate VPCs
├── Service-A calls: http://service-b.my-network.lattice.amazonaws.com
├── Auth: IAM policy per service (identity-based, not network-based)
├── No TGW, no NLB, no endpoints, no route tables
├── Bidirectional (all services in network can call each other)
└── AWS manages routing under the hood

When to use:
├── HTTP/gRPC microservices calling cross-VPC
├── Want IAM auth per service (Zero Trust at service level)
├── Greenfield builds
└── Don't want TGW cost/complexity for service calls

Still need TGW for:
├── On-prem (DX), non-HTTP (databases, MQ), network inspection, VPN
```

---

## AWS Cloud WAN

```
What: managed global WAN (replaces TGW + peering + DX config per region)

Old way (your org):
├── TGW per region + TGW peering between regions + DX Gateway
├── Route tables per TGW configured manually
├── You manage: everything

Cloud WAN way:
├── ONE global network definition
├── Segments: prod, dev, PCI (like TGW route tables but global)
├── Attach: VPCs, DX, VPN to the global network
├── Policies: "prod can reach shared but not dev"
├── AWS manages: inter-region routing, backbone, redundancy
└── You define WHAT connects. AWS handles HOW.

Use when: 10+ regions, want AWS to manage backbone
Stay with TGW: already working, 1-3 regions, need fine-grained control
```

---

## AWS Global Accelerator

```
What: static anycast IPs routing to your app in any region
Solves: DNS TTL delay on failover (Route53 = 60 sec TTL. GA = < 30 sec)

How:
├── Two static IPs (same IPs globally, never change)
├── Traffic enters AWS edge network (closest to user)
├── AWS routes to healthy endpoint (any region)
├── Failover: < 30 seconds (no DNS resolution needed)
├── Client IP never changes (no cache to expire)

vs Route53 failover: Route53 = DNS based (TTL delay). GA = network based (instant).
vs CloudFront: CloudFront = HTTP caching + routing. GA = any TCP/UDP routing (no cache).

Use when: RTO < 60 sec needed, static IPs required, non-HTTP workloads
```

---

## Gateway Load Balancer (GWLB)

```
What: load balancer for scaling third-party firewall appliances
Solves: horizontally scale Palo Alto / Fortinet VMs

How:
├── GWLB in traffic path (transparent, GENEVE encapsulation)
├── Routes traffic to pool of firewall instances
├── Firewalls inspect → return to GWLB → forward to destination
├── Add more firewall instances = more capacity

vs Network Firewall: NF = AWS managed (Suricata). GWLB = bring your own (Palo Alto).
Use GWLB when: must use third-party firewall (existing rules, vendor requirement)
Use Network Firewall when: AWS managed acceptable (simpler, cheaper)
```

---

## TGW Connect

```
What: attach SD-WAN appliances to TGW via GRE + BGP
Solves: higher bandwidth than VPN (5 Gbps per peer vs 1.25 Gbps per VPN tunnel)

Normal VPN → TGW: 1.25 Gbps per tunnel (IPSec)
TGW Connect: 5 Gbps per peer, 4 peers = 20 Gbps (GRE)

Use when: SD-WAN overlay network (Cisco SD-WAN, Aruba) needs TGW integration
```

---

## Prefix Lists

```
What: named list of CIDR blocks, reusable in SGs, route tables
Solves: manage 50 CIDRs in one place (update once, applies everywhere)

Example: prefix list "on-prem-ranges" = 172.16.0.0/12, 192.168.0.0/16
├── SG rule: allow from prefix-list "on-prem-ranges" port 443
├── CIDR changes? Update prefix list once → all SGs updated automatically
└── AWS managed prefix lists: CloudFront IPs, S3 IPs (always current)
```

---

## PrivateLink vs VPC Endpoint vs Endpoint Service

```
VPC Endpoint (consumer side): "I want private access to a service"
├── Gateway endpoint: S3 + DynamoDB only (free, route-table based)
└── Interface endpoint: everything else (ENI with private IP, $0.01/hr/AZ)

Endpoint Service (producer side): "I'm exposing my service via PrivateLink"
├── NLB in front of your service → create endpoint service
├── Consumers create interface endpoints to reach you
└── Traffic: consumer → interface endpoint → AWS backbone → your NLB → your app

PrivateLink: the underlying TECHNOLOGY (not a separate thing you configure)
├── Powers interface endpoints
├── Private, AWS backbone, no internet
```

---

## Network Firewall vs SGs vs NACLs vs WAF

```
| Layer | Tool | Inspects | Where |
|-------|------|----------|-------|
| L7 HTTP content | WAF | SQLi, XSS, bots, rate limit | CloudFront, ALB |
| L7 domains/IPS | Network Firewall | Domains, Suricata rules | Inspection VPC |
| L4 port/protocol | Security Groups | Stateful, per instance | ENI level |
| L4 port/protocol | NACLs | Stateless, per subnet | Subnet level |
| L3 routing | Route Tables | Where traffic goes | Subnet level |
| L3 network path | TGW Route Tables | Which VPCs talk | TGW level |
```

---

## VPC Flow Logs vs Traffic Mirroring vs Reachability Analyzer

```
Flow Logs: metadata (who talked to whom, accept/reject, bytes)
Traffic Mirroring: full packet copy (actual content → IDS tool)
Reachability Analyzer: "can A reach B?" without sending traffic (path analysis)
```
