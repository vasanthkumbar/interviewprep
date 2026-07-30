# Enterprise VPC Types in Large-Scale Implementations

## The Complete Set

```
NETWORK VPCs (owned by network team):
├── Egress VPC       - internet exit (NAT, proxy)
├── Ingress VPC      - internet entry (ALB, WAF, Shield)
├── Inspection VPC   - firewall (east-west + north-south)
├── Shared Services  - DNS, VPC endpoints, CI/CD
└── VPN VPC          - terminates vendor/partner VPNs

WORKLOAD VPCs (owned by app teams):
├── Application VPC  - runs apps (one per app/team)
└── Data VPC         - databases (separate if compliance requires)

SPECIAL PURPOSE:
├── Sandbox VPC      - developer experimentation (isolated, budget-capped)
├── Management VPC   - bastions/jump hosts (legacy, use SSM instead)
└── DMZ VPC          - semi-trusted buffer (overlaps with Ingress concept)
```

---

## Each One's Job

| VPC | Contains | Why Separate |
|-----|----------|-------------|
| Egress | NAT Gateways, optional proxy (Squid/Zscaler) | Cost savings + central control of outbound |
| Ingress | Public ALB/NLB, WAF, Shield | One security perimeter for all inbound |
| Inspection | AWS Network Firewall (or Palo Alto) | Inspect lateral movement between VPCs |
| Shared Services | VPC endpoints, DNS resolvers, AD connectors, package mirrors | Avoid duplicating in every account |
| VPN | Customer Gateway, VPN tunnels | Isolate vendor entry from production |
| Application | ECS/EKS/EC2, internal ALB | Business workloads (private only, no IGW) |
| Data | RDS, Aurora, Redshift, ElastiCache | Stricter access controls (PCI separation) |
| Sandbox | Whatever devs want | Isolated, budget-limited, no prod access |

---

## How They Connect

```
                    Internet
                       │
              ┌────────┴────────┐
              ▼                  ▼
       ┌────────────┐    ┌────────────┐
       │ Ingress VPC│    │ Egress VPC │
       │ (ALB, WAF) │    │ (NAT,Proxy)│
       └─────┬──────┘    └─────┬──────┘
             │                  │
             └────────┬─────────┘
                      │
              ┌───────┴────────┐
              │ Inspection VPC  │
              │ (Firewall)      │
              └───────┬────────┘
                      │
               Transit Gateway
                      │
    ┌─────────┬───────┼───────┬──────────┐
    ▼         ▼       ▼       ▼          ▼
App VPCs  Shared   VPN VPC  Data VPC  Sandbox
(private) Services (vendors) (DBs)    (isolated)
                      │
               Transit Gateway
                      │
              Direct Connect → On-Premises
```

---

## What's Needed at What Scale

| VPC Type | 5 accounts | 100+ accounts |
|----------|-----------|---------------|
| Egress | No (NAT per VPC) | ✅ Centralized |
| Ingress | No (ALB per app) | ✅ Centralized |
| Inspection | No | ✅ Required (compliance) |
| Shared Services | Maybe | ✅ Critical |
| VPN | No | ✅ If vendors |
| App VPCs | 1-5 | 50-200+ |
| Sandbox | No | ✅ |
| Management/Bastion | Maybe | ❌ Use SSM |

---

## Egress VPC Explained

```
Without: 50 accounts × NAT Gateway = $1,600/month + no central control
With:    1 Egress VPC with NAT = $32/month + all outbound logged centrally

Flow: App VPC → TGW → Egress VPC → NAT → Internet
```

## Ingress VPC Explained

```
Without: each app has public ALB + WAF separately (inconsistent security)
With:    1 Ingress VPC with ALB + WAF + Shield (one perimeter, consistent)

Flow: Internet → Ingress VPC (ALB + WAF) → TGW → App VPC (private)
```

---

## Interview One-Liner

> "Purpose-specific VPCs: egress for controlled outbound, ingress for secure inbound with WAF, inspection for east-west firewall, shared services for DNS/endpoints. Workload VPCs are fully private - no public subnets, no IGW. Everything connects via TGW with route tables controlling the flows."
