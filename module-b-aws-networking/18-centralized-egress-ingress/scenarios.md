# Centralized Egress & Ingress - Scenarios

## Scenario 1: Migrate from Per-VPC NAT to Centralized

> "50 VPCs each have their own NAT Gateways (150 total across 3 AZs). Monthly cost: $4,800 just in hourly fees. Migrate to centralized egress."

**Answer:**
```
Target: One egress VPC with 3 NAT Gateways, all spokes route through TGW.

Migration (phased, no downtime):
├── Week 1: Deploy egress VPC with NAT + TGW attachment
├── Week 2: Update TGW RT to route 0.0.0.0/0 → egress VPC for test accounts
├── Week 3: Validate (internet works from test accounts via centralized NAT)
├── Week 4-6: Batch migrate remaining accounts (update VPC route tables)
│   ├── Remove per-VPC NAT Gateways after validation
│   └── Each VPC: change 0.0.0.0/0 from local NAT → TGW
├── Week 7: Remove all old NAT Gateways (confirm zero traffic first)

Savings: $4,800 → $96/month (NAT) + ~$800 TGW data processing = ~$4K/month saved

Risk: centralized NAT = single exit point. If egress VPC has issue, all VPCs lose internet.
Mitigate: NAT in 3 AZs, CloudWatch alarms, auto-recovery. Keep VPN as backup.
```

## Scenario 2: Web Application Needs WAF + DDoS Protection

> "New customer-facing web app needs production-grade security: WAF, DDoS protection, and TLS. Should each app team set this up themselves?"

**Answer:**
```
No. Centralized ingress pattern:

Centralized Ingress VPC:
├── CloudFront (edge CDN + WAF + Shield)
├── ALB (private, in ingress VPC)
├── WAF rules (CommonRuleSet + KnownBadInputs + rate-limit + geo-block)
├── Shield Advanced on CloudFront + ALB
├── ACM certificate (auto-renewing)
└── TGW routes backend traffic to app VPCs (private)

Flow: Internet → CloudFront → WAF → ALB (ingress VPC) → TGW → App VPC

Why centralized:
├── Consistent security (one WAF rule set, not 10 different configs)
├── One Shield subscription (not per-app)
├── Platform team manages, app teams just register their paths
├── App VPCs stay fully private (no public subnets, no IGW)
└── One place to audit all inbound traffic
```

## Scenario 3: App Needs to Call External API but Centralized Egress Blocks It

> "Developer says their app can't reach api.newvendor.com. Centralized egress has domain filtering. How to handle?"

**Answer:**
```
Process (not just "add the domain"):
├── Developer requests: new domain needed (Jira ticket)
├── Security reviews: is this vendor approved? Is the domain safe?
├── If approved: PR to add domain to Network Firewall allow-list
├── Review + merge → pipeline deploys updated rule
├── Developer retries: works within minutes
└── Audit trail: who requested, who approved, when added

If urgent (production broken):
├── On-call can add domain immediately (break-glass)
├── Creates ticket for retroactive approval
├── Reviewed in next business day
└── If not approved: removed and alternative found

Architecture: domain allow-list in Network Firewall (stateful rule group)
Lives in: inspection VPC (traffic path: spoke → TGW → firewall → egress → internet)
```

## Scenario 4: One App Needs Static Outbound IP (Vendor Firewall Whitelist)

> "A vendor requires your app to call from a fixed IP (they whitelist it). But centralized NAT IPs are shared across 50 accounts. How?"

**Answer:**
```
Options:

Option 1: Dedicated Elastic IP on centralized NAT for this app
├── Assign EIP to a NAT Gateway reserved for this app's traffic
├── Route only this app's traffic to that specific NAT (via specific route)
├── Pro: uses existing centralized pattern
├── Con: complex routing (app-specific route in TGW)

Option 2: Dedicated NAT in app's own VPC (just for this case)
├── This one VPC gets its own NAT with EIP (not centralized)
├── Only for vendor-whitelist requirement
├── Pro: simple, isolated
├── Con: exception to centralized pattern (document it)

Option 3: AWS Global Accelerator (static IPs without NAT)
├── 2 static anycast IPs
├── App traffic → GA → reaches vendor from those IPs
├── Pro: static IPs, no NAT needed
├── Con: GA cost, only works for specific protocols

Recommendation: Option 2 (dedicated NAT for this app). Document as exception.
Don't over-engineer the centralized pattern for one edge case.
```

## Scenario 5: Centralized Ingress ALB Reaching Multiple Backend VPCs

> "Centralized ALB needs to route /payments to VPC-A, /orders to VPC-B, /users to VPC-C. All in different accounts. How does ALB reach them?"

**Answer:**
```
Option A: ALB → TGW → backend VPCs (IP targets)
├── ALB target group: IP type (not instance)
├── Register backend IPs in target group (private IPs in other VPCs)
├── ALB's VPC connected to TGW → can reach backend VPCs
├── Path-based routing: /payments → TG-payments (IPs in VPC-A)
├── Pro: one ALB, path routing, standard pattern
└── Con: must update target IPs if backends scale (use Lambda to auto-register)

Option B: ALB → PrivateLink → backend NLBs
├── Each backend has NLB → exposed via PrivateLink
├── Ingress VPC has interface endpoints for each backend
├── ALB routes to endpoint IPs
├── Pro: backends don't need TGW connectivity
└── Con: NLB per backend, more complex setup

Option C: Separate ALB per backend (in their own VPCs)
├── Each app VPC has its own internal ALB
├── CloudFront routes different paths to different ALB origins
├── Pro: fully independent, no shared ALB
└── Con: more ALBs, more cost, each needs own WAF/cert

Recommendation: Option A for most enterprises (ALB + TGW + IP targets).
```
