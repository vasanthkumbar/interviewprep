# Topic 18: Centralized Internet Egress & Ingress

## Table of Contents
- [What It Is](#what-it-is)
- [Centralized Egress](#centralized-egress)
- [Centralized Ingress](#centralized-ingress)
- [Combined Architecture](#combined-architecture)
- [Cost Comparison](#cost-comparison)
- [Architecture Decisions](#architecture-decisions)
- [Interview Talking Points](#interview-ready-talking-points)
- [References](#references)

---

## What It Is

Instead of every VPC having its own NAT Gateway (outbound) and ALB (inbound), centralize them in one or two VPCs. Saves cost, enables consistent security controls.

---

## Centralized Egress

### The Problem (Per-VPC NAT)

```
50 VPCs × 3 AZ NAT Gateways = 150 NATs
Cost: 150 × $32/month = $4,800/month (just hourly fees)
Plus: $0.045/GB processing on each

No central control: each VPC exits to internet independently.
No visibility: can't see all outbound traffic in one place.
```

### The Solution (Centralized Egress VPC)

```
All spoke VPCs route 0.0.0.0/0 → TGW → Egress VPC → NAT → Internet

Egress VPC:
├── Public subnets (3 AZs) with NAT Gateways
├── TGW subnets (3 AZs) for TGW attachment
├── Optional: forward proxy (Squid/Zscaler) for URL filtering
└── Route table: TGW subnet → NAT, NAT subnet → IGW

Cost: 3 NAT Gateways = $96/month (vs $4,800)
Plus: TGW data processing $0.02/GB (trade-off)
```

### Traffic Flow

```
App VPC (private, no IGW, no NAT):
├── Route table: 0.0.0.0/0 → TGW
│
TGW (RT-Prod):
├── 0.0.0.0/0 → Egress VPC attachment
│
Egress VPC:
├── TGW subnet RT: 0.0.0.0/0 → NAT Gateway
├── NAT translates private IP → public IP
├── Public subnet RT: 0.0.0.0/0 → Internet Gateway
│
Internet ← response returns same path (stateful NAT)
```

### Architecture Diagram

```
┌────────┐  ┌────────┐  ┌────────┐
│ VPC-A  │  │ VPC-B  │  │ VPC-C  │  (all private, no IGW)
│ App    │  │ App    │  │ App    │
└───┬────┘  └───┬────┘  └───┬────┘
    │            │            │
    └────────────┼────────────┘
                 │ 0.0.0.0/0 → TGW
                 ▼
          Transit Gateway
                 │ 0.0.0.0/0 → Egress VPC
                 ▼
         ┌──────────────────────┐
         │    Egress VPC         │
         │                      │
         │  TGW Subnet → NAT   │
         │  NAT Gateway (×3 AZ)│
         │  Public Subnet → IGW │
         │                      │
         │  Optional:           │
         │  • Squid proxy       │
         │  • URL filtering     │
         │  • Logging           │
         └──────────┬───────────┘
                    │
                    ▼
                Internet
```

### With Proxy (URL Filtering)

```
Egress VPC with proxy:
├── TGW subnet → Proxy (NLB → EC2/Fargate running Squid)
├── Proxy checks: is destination URL on allow-list?
│   ├── Yes → forward to NAT → internet
│   └── No → block + log
├── NAT → IGW → internet
└── Benefit: can block outbound traffic to unapproved domains
    (similar to Network Firewall domain filtering but at proxy layer)
```

---

## Centralized Ingress

### The Problem (Per-VPC Public ALB)

```
10 public-facing apps × ALB = 10 ALBs × $16/month = $160/month
Each needs: public subnet, IGW, WAF, Shield separately
Inconsistent security: each team configures WAF differently
```

### The Solution (Centralized Ingress VPC)

```
One Ingress VPC with shared ALB/NLB:
├── Public ALB with WAF (one rule set, consistent)
├── Shield Advanced (one subscription protects all)
├── CloudFront (optional, for caching + edge security)
├── Target groups route to backend VPCs via TGW or PrivateLink
└── One security perimeter for all inbound traffic

Traffic: Internet → CloudFront → ALB (Ingress VPC) → TGW → App VPC (private)
```

### Architecture Diagram

```
                Internet
                   │
           ┌───────┴───────┐
           │  CloudFront    │ (optional: caching + edge WAF)
           └───────┬───────┘
                   │
           ┌───────┴───────────────────┐
           │     Ingress VPC            │
           │                           │
           │  ┌─────────────────────┐  │
           │  │ ALB (public)        │  │
           │  │ ├── WAF attached    │  │
           │  │ ├── Shield Advanced │  │
           │  │ └── SSL termination │  │
           │  └──────────┬──────────┘  │
           │             │              │
           │  Target groups:           │
           │  ├── /payments → TGW →    │
           │  ├── /orders → TGW →      │
           │  └── /api → TGW →         │
           └─────────────┬─────────────┘
                         │
                  Transit Gateway
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
    ┌──────────┐  ┌──────────┐  ┌──────────┐
    │Payments  │  │Orders    │  │API       │
    │VPC       │  │VPC       │  │VPC       │
    │(private) │  │(private) │  │(private) │
    └──────────┘  └──────────┘  └──────────┘
```

### Alternative: ALB per App but in Ingress VPC

```
For apps needing separate ALBs (different certs, different scaling):
├── Multiple ALBs in same Ingress VPC
├── Still: shared WAF rules, shared Shield, one security perimeter
├── Path-based routing on shared ALB when possible
└── Separate ALBs only when required (different domains/certs)
```

---

## Combined Architecture (Egress + Ingress + Inspection)

```
                    Internet
                       │
              ┌────────┴────────┐
              │                  │
              ▼                  ▼
       ┌────────────┐    ┌────────────┐
       │ Ingress VPC│    │ Egress VPC │
       │ (ALB, WAF) │    │ (NAT,Proxy)│
       │ INBOUND    │    │ OUTBOUND   │
       └─────┬──────┘    └─────┬──────┘
             │                  │
             └────────┬─────────┘
                      │
              ┌───────┴────────┐
              │ Inspection VPC  │  (Network Firewall)
              │ ALL traffic     │
              │ passes here     │
              └───────┬────────┘
                      │
               Transit Gateway
                      │
    ┌─────────────────┼─────────────────┐
    ▼                 ▼                 ▼
 App VPCs      Shared Services     On-Prem (DX)
 (private)     (DNS, CI/CD)
```

**Route table design for combined:**
```
RT-Spokes:
├── 0.0.0.0/0 → Inspection VPC (all traffic inspected first)
├── Then firewall decides: egress traffic → Egress VPC
│                          east-west → destination VPC directly

RT-Firewall:
├── 0.0.0.0/0 → Egress VPC (internet-bound after inspection)
├── 10.x.x.x/x → specific spoke VPCs (east-west after inspection)
└── Return traffic from Ingress → spoke VPCs

RT-Ingress:
├── 10.0.0.0/8 → Inspection VPC (inbound traffic also inspected)
└── Firewall forwards to correct spoke
```

---

## Cost Comparison

| Pattern | 50 Accounts | Monthly Cost |
|---------|-------------|-------------|
| Per-VPC NAT (3 AZ each) | 150 NATs | $4,800 + data |
| Centralized NAT | 3 NATs in Egress VPC | $96 + TGW data ($0.02/GB) |
| Break-even | ~100 TB/month | Above this: per-VPC NAT cheaper per-GB |
| Per-VPC ALB | 10 ALBs | $160 + WAF per ALB |
| Centralized ALB | 1-2 ALBs | $32 + one WAF |

**Rule:** Centralized is cheaper unless data volume through TGW is extremely high (>100TB/month). Most enterprises are well below this.

---

## Architecture Decisions

| Decision | Guidance |
|----------|----------|
| Centralized vs per-VPC NAT | Centralized for 10+ VPCs. Per-VPC only if < 5 VPCs or extreme data volume. |
| Proxy vs Network Firewall | Network Firewall for domain filtering. Proxy if you need URL-path filtering or caching. |
| Centralized ALB vs per-app | Centralized if apps share domain. Per-app ALB (in ingress VPC) if different certs/domains. |
| Ingress + Egress same VPC? | Separate. Different concerns, different route tables, cleaner. |
| Inspection before egress? | Yes for regulated. Traffic flow: spoke → firewall → egress → internet. |

---

## Interview-Ready Talking Points

1. "Centralized egress: one VPC with NAT, all spokes route 0.0.0.0/0 through TGW. Saves $4K+/month at 50 accounts vs per-VPC NAT."

2. "Centralized ingress: shared ALB with WAF and Shield in one VPC. One security perimeter, consistent rules, one place to audit."

3. "For regulated environments: spoke → firewall inspection → then egress/ingress. All traffic inspected regardless of direction."

4. "Break-even: centralized wins unless TGW data processing ($0.02/GB) exceeds per-VPC NAT processing ($0.045/GB) - which means you'd need over 100TB/month."

5. "Separate ingress and egress VPCs. Different concerns, different route tables, easier to reason about."

---

## References

- [Centralized Egress (AWS Blog)](https://aws.amazon.com/blogs/networking-and-content-delivery/creating-a-single-internet-exit-point-from-multiple-vpcs-using-aws-transit-gateway/)
- [Centralized Ingress (AWS Blog)](https://aws.amazon.com/blogs/networking-and-content-delivery/centralized-access-to-vpc-private-endpoints/)
- [NAT Gateway Pricing](https://aws.amazon.com/vpc/pricing/)
- [Multi-VPC Network Architecture](https://docs.aws.amazon.com/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/welcome.html)
