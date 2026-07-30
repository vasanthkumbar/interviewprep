# OUs and Landing Zone: Global vs Regional

## Quick Answer

OUs and Organizations are **GLOBAL**. Resources inside accounts are **REGIONAL**.

## What's Global vs Regional

| Global (no region) | Regional (specific region) |
|---|---|
| Organizations, OUs, SCPs | VPCs, subnets, TGW |
| IAM roles and policies | EC2, ECS, Lambda |
| Route53, CloudFront | RDS, DynamoDB tables |
| IAM Identity Center (SSO) | ALB/NLB, KMS keys |
| S3 bucket names | CloudWatch logs/metrics |

## One Account = All Regions

An account isn't tied to one region. Single account can have resources in any region:

```
Account: payments-prod (111111111111)
├── us-east-1: VPC, EC2, RDS primary ✓
├── us-west-2: VPC, RDS replica ✓
├── eu-west-1: (nothing, but allowed)
└── ap-southeast-1: ❌ BLOCKED BY SCP
```

## You Don't Create Separate OUs Per Region

```
WRONG:                      CORRECT:
├── OU: Prod-US-East        ├── OU: Production
├── OU: Prod-US-West        │   ├── payments-prod (multi-region in one account)
├── OU: Prod-EU             │   └── payments-eu-prod (region-locked by SCP)
```

## Two Approaches

**Same account, multiple regions:**
- payments-prod has resources in us-east-1 + us-west-2
- Use for: same team, same app, DR needed

**Separate accounts per region (data residency):**
- payments-us-prod (SCP: only US regions)
- payments-eu-prod (SCP: only EU regions)
- Use for: GDPR - physically prevent EU data in US

## Network Hub: One Account, Multiple Regions

```
Account: network-hub
├── us-east-1: TGW-East, IPAM 10.1.0.0/16, DX
├── us-west-2: TGW-West, IPAM 10.2.0.0/16, VPN
├── eu-west-1: TGW-EU, IPAM 10.3.0.0/16, DX
└── TGW Peering: East ↔ West ↔ EU
```

One account manages networking in ALL regions.

## What Must Be Deployed Per Region

```
Account baseline (AFT) deploys to BOTH regions:
├── VPC (different CIDR per region)
├── TGW attachment (to regional TGW)
├── VPC endpoints
├── Config recorder (per region)
├── GuardDuty detector (per region)
└── Security groups
```
