# Hybrid DNS - Scenarios

## Scenario 1: On-Prem Apps Can't Resolve AWS Private Hostnames

> "After migrating databases to RDS, on-prem applications can't resolve the RDS endpoint (mydb.cluster-xyz.us-east-1.rds.amazonaws.com). How do you fix this?"

**Answer:**
```
Problem: on-prem DNS doesn't know about AWS private hostnames.

Fix: Route53 Resolver Inbound Endpoint

1. Create Inbound Endpoint in shared services VPC (2 IPs for HA):
   ├── IP-1: 10.0.1.5 (AZ-a)
   └── IP-2: 10.0.2.5 (AZ-b)

2. On-prem DNS: add conditional forwarder
   ├── *.us-east-1.rds.amazonaws.com → forward to 10.0.1.5, 10.0.2.5
   ├── *.internal.company.com → forward to 10.0.1.5, 10.0.2.5
   └── (anything AWS-related → forward to inbound endpoint)

3. Result: on-prem app asks for RDS endpoint → on-prem DNS → forwards to
   AWS inbound endpoint → Route53 resolves from private hosted zone → returns IP

Network path: on-prem DNS → Direct Connect → VPC → Inbound Endpoint → Route53
```

## Scenario 2: AWS Lambda Can't Resolve On-Prem Hostname

> "Lambda in VPC calls legacy-mainframe.corp.company.com but gets NXDOMAIN. This hostname only exists in on-prem DNS."

**Answer:**
```
Fix: Route53 Resolver Outbound Endpoint + Resolver Rule

1. Outbound Endpoint in shared services VPC (sends queries to on-prem)
2. Resolver Rule: *.corp.company.com → forward to on-prem DNS IPs (172.16.1.10, 172.16.1.11)
3. Share rule via RAM to all accounts (automatic, org-level)
4. Lambda's VPC picks up the shared rule → queries for corp.company.com forwarded to on-prem

Result: Lambda asks for legacy-mainframe.corp.company.com → VPC resolver → outbound endpoint
→ DX → on-prem DNS → returns IP → Lambda connects.
```

## Scenario 3: DNS Split-Horizon for API That's Both Public and Internal

> "api.company.com needs to resolve to public ALB IP (52.x.x.x) for external users, but private ALB IP (10.x.x.x) for internal services. Design this."

**Answer:**
```
Split-horizon DNS:

Public hosted zone (Route53, internet-facing):
└── api.company.com → A record → 52.1.2.3 (public ALB)

Private hosted zone (associated with VPCs):
└── api.company.com → A record → 10.1.0.50 (internal ALB)

Behavior:
├── External user resolves: hits public zone → 52.1.2.3 (public ALB → CloudFront)
├── Internal service resolves: private zone WINS inside VPC → 10.1.0.50 (direct, no internet)
└── On-prem resolves: via inbound endpoint → private zone → 10.1.0.50

Key: private hosted zone takes precedence inside VPC over public zone.
No config needed for this - it's default Route53 behavior.
```

## Scenario 4: New Account Can't Resolve Internal DNS

> "Newly vended account's VPC can't resolve *.internal.company.com. Other accounts can. What's missing?"

**Answer:**
```
Checklist:
1. Is the private hosted zone shared via RAM to this account? 
   → Check RAM share principal association includes this account's OU
   
2. Is the VPC associated with the private hosted zone?
   → Even if shared, VPC must be explicitly associated
   → AFT baseline should do this automatically
   
3. Are resolver rules shared to this account?
   → *.corp.company.com forwarding rule must be in this VPC
   → Check RAM share for resolver rules

Most likely: AFT baseline didn't run correctly for this account.
Fix: re-run the account customization → associates VPC with private zone + applies shared rules.

Prevention: add to AFT global customization:
├── Associate VPC with shared private hosted zones
├── Accept shared resolver rules
└── Validate DNS resolution as post-vending test
```

## Scenario 5: DNS Failover Between Regions

> "Primary app in us-east-1, DR in us-west-2. How does DNS failover work for both external users and internal services?"

**Answer:**
```
External (public DNS):
├── Route53 failover routing policy:
│   ├── Primary: api.company.com → us-east-1 ALB (health check on /health)
│   └── Secondary: api.company.com → us-west-2 ALB (only if primary unhealthy)
├── Health check fails → Route53 returns DR ALB IP
└── TTL 60 seconds → clients switch within ~60 sec

Internal (private DNS):
├── Same pattern but with private hosted zones:
│   ├── api.internal.company.com → primary private ALB IP (health checked)
│   └── Failover record → DR private ALB IP
├── Internal services also get DNS failover
└── OR: use internal ALB in both regions + Global Accelerator for instant failover

On-prem:
├── On-prem queries via inbound endpoint → gets same failover answer
├── On-prem apps automatically redirected to DR (via DNS)
└── DX must reach DR region (TGW peering or separate DX)
```
