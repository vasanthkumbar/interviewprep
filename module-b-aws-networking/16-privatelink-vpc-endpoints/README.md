# Topic 16: PrivateLink & VPC Endpoints at Scale

## Table of Contents
- [What It Is](#what-it-is)
- [Gateway vs Interface Endpoints](#gateway-vs-interface-endpoints)
- [PrivateLink (Cross-Account Service Exposure)](#privatelink-cross-account-service-exposure)
- [When PrivateLink vs TGW](#when-privatelink-vs-tgw)
- [Endpoint Policies](#endpoint-policies)
- [Centralized vs Per-VPC Endpoints](#centralized-vs-per-vpc-endpoints)
- [Architecture Decisions](#architecture-decisions)
- [Interview Talking Points](#interview-ready-talking-points)
- [References](#references)

---

## What It Is

VPC Endpoints let you access AWS services (S3, DynamoDB, ECR) or other VPCs' services PRIVATELY - without traffic going to the internet or through NAT.

PrivateLink is the technology that powers interface endpoints AND lets you expose your own services to other VPCs/accounts privately.

```
Without endpoints:
  App → NAT Gateway ($0.045/GB) → Internet → S3 public endpoint
  Slow, costs money, traffic leaves your network

With endpoint:
  App → VPC Endpoint → S3 (directly, private, free for gateway)
  Fast, free (gateway), traffic stays on AWS backbone
```

---

## Gateway vs Interface Endpoints

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                   │
│  GATEWAY ENDPOINT (route-table based):                           │
│  ├── Services: S3 and DynamoDB ONLY                             │
│  ├── How: adds a route in your VPC route table                  │
│  ├── Cost: FREE (no hourly, no per-GB)                          │
│  ├── Access: via route table entry (prefix list)                │
│  └── One per VPC (not per subnet/AZ)                            │
│                                                                   │
│  INTERFACE ENDPOINT (ENI-based / PrivateLink):                   │
│  ├── Services: 100+ AWS services (ECR, STS, SSM, KMS, etc.)    │
│  ├── How: creates ENI in your subnet with private IP            │
│  ├── Cost: $0.01/hr per AZ + $0.01/GB processed                │
│  ├── Access: via DNS (resolves to private IP)                   │
│  ├── One per AZ per service                                     │
│  └── Can attach security groups                                 │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

**When to use which:**
```
S3 or DynamoDB → ALWAYS Gateway (free, simple, no reason not to)
Everything else → Interface (only option)
```

**Common interface endpoints for enterprise:**
```
Must-have for private subnets:
├── com.amazonaws.{region}.ecr.dkr      (pull container images)
├── com.amazonaws.{region}.ecr.api      (ECR API)
├── com.amazonaws.{region}.logs          (CloudWatch Logs)
├── com.amazonaws.{region}.monitoring    (CloudWatch Metrics)
├── com.amazonaws.{region}.sts           (assume roles)
├── com.amazonaws.{region}.ssm           (Systems Manager)
├── com.amazonaws.{region}.ssmmessages   (Session Manager)
├── com.amazonaws.{region}.kms           (encryption)
└── com.amazonaws.{region}.secretsmanager (secrets)

Plus gateway:
├── com.amazonaws.{region}.s3            (FREE - always add this)
└── com.amazonaws.{region}.dynamodb      (FREE)
```

---

## PrivateLink (Cross-Account Service Exposure)

PrivateLink lets you expose YOUR service to other VPCs without peering, TGW, or internet.

```
PRODUCER (Account A - owns the service):
├── Runs a service behind an NLB (Network Load Balancer)
├── Creates a VPC Endpoint Service pointing to the NLB
└── Grants permission to consumer accounts

CONSUMER (Account B - wants to use the service):
├── Creates an Interface Endpoint pointing to the Endpoint Service
├── Gets a private IP in their VPC (ENI)
└── Calls the service using that private IP (or private DNS)

Traffic: Consumer VPC → private IP (ENI) → AWS backbone → Producer NLB → Service
Never crosses internet. No VPC peering needed. No TGW needed.
```

**Architecture:**
```
Account A (Producer)                    Account B (Consumer)
┌─────────────────────┐               ┌─────────────────────┐
│                     │               │                     │
│  Service (ECS/EC2)  │               │  Application        │
│       │             │               │       │             │
│       ▼             │               │       ▼             │
│  NLB (internal)     │   PrivateLink │  Interface Endpoint │
│       │             │◄──────────────│  (private IP: ENI)  │
│       ▼             │   (AWS        │                     │
│  VPC Endpoint       │    backbone)  │  DNS: service.vpce  │
│  Service            │               │  → resolves to ENI  │
│                     │               │                     │
└─────────────────────┘               └─────────────────────┘
```

**Real-world use cases:**
```
├── Shared API platform exposed to 50 app accounts
├── Database proxy service (one account hosts, many consume)
├── Vendor providing SaaS to you privately (Datadog, Snowflake)
├── Central logging/monitoring endpoint
└── Cross-account service mesh without TGW
```

---

## When PrivateLink vs TGW

```
┌───────────────────────────────────────────────────────────────────┐
│  Use PrivateLink when:                                             │
│  ├── One specific service exposed to many consumers               │
│  ├── Overlapping CIDRs (PrivateLink doesn't care about CIDRs)   │
│  ├── You want per-service access control (not full network access)│
│  ├── Consumer only needs ONE service, not full VPC connectivity   │
│  └── Vendor exposing their service to you (Snowflake, Datadog)   │
│                                                                    │
│  Use TGW when:                                                     │
│  ├── Full VPC-to-VPC connectivity needed                          │
│  ├── Multiple services in both directions                         │
│  ├── On-prem access needed (DX → TGW)                           │
│  ├── Centralized inspection required (firewall)                   │
│  └── Many-to-many communication pattern                           │
└───────────────────────────────────────────────────────────────────┘
```

**Key difference:**
```
TGW: "I want these two VPCs to be able to talk freely"
     (full network connectivity, any port, any service)

PrivateLink: "I want Account B to access ONLY this one service in Account A"
             (surgical, per-service, one direction)
```

**CIDRs:**
```
TGW: CIDRs MUST NOT overlap (routing won't work)
PrivateLink: CIDRs CAN overlap (uses ENI private IPs, not CIDR routing)
```

---

## Endpoint Policies

You can restrict WHAT an endpoint allows (defense in depth):

```json
// S3 Gateway Endpoint Policy: only allow access to company buckets
{
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::company-*/*"
    },
    {
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": "arn:aws:s3:::*",
      "Condition": {
        "StringNotEquals": {
          "aws:PrincipalOrgID": "o-abc123"
        }
      }
    }
  ]
}
```

**Why this matters:** Without endpoint policy, any IAM principal in the VPC can access ANY S3 bucket (including attacker-controlled buckets for data exfiltration). Endpoint policy adds a network-level restriction.

---

## Centralized vs Per-VPC Endpoints

```
Per-VPC (simple, expensive at scale):
├── Each of 50 VPCs has 8 interface endpoints
├── 50 × 8 × $7.30/month = $2,920/month
├── Simple to manage (each VPC is self-contained)
└── No cross-VPC dependency

Centralized in Shared VPC (cheaper, shared via RAM or PrivateLink):
├── One VPC with 8 endpoints
├── Shared to other VPCs via:
│   ├── VPC sharing (RAM) - consumers launch in shared subnets
│   └── OR Route53 private hosted zone alias (DNS points to central endpoints)
├── Cost: 8 × $7.30 = $58/month
└── Trade-off: dependency on shared VPC, more complex DNS

Hybrid (recommended for enterprise):
├── Gateway endpoints (S3, DynamoDB): per-VPC (free, no reason to share)
├── High-use endpoints (ECR, Logs, STS): centralized in shared VPC
├── Sensitive endpoints (KMS, SecretsManager): per-VPC (security isolation)
└── Balance cost vs isolation
```

---

## Architecture Decisions

| Decision | Guidance |
|----------|----------|
| Gateway vs Interface | S3/DynamoDB = gateway (free). Everything else = interface. |
| PrivateLink vs TGW | PrivateLink for single-service access. TGW for full VPC connectivity. |
| Endpoint placement | Per-VPC for security-sensitive. Centralized for cost optimization. |
| Endpoint policies | Always on S3 gateway (prevent exfiltration to non-company buckets). |
| Private DNS | Enable on interface endpoints so `s3.amazonaws.com` resolves to private IP. |
| Overlapping CIDRs | PrivateLink is the ONLY option (TGW can't route overlapping). |

---

## Interview-Ready Talking Points

1. "Gateway endpoints for S3 and DynamoDB - free, always deploy. Interface endpoints for everything else - costs $7/month per AZ per service."

2. "PrivateLink when I need surgical per-service access between accounts, especially with overlapping CIDRs. TGW when I need full VPC-to-VPC network connectivity."

3. "Endpoint policies on S3 gateway endpoint prevent data exfiltration to attacker-controlled buckets. It's a network-level control independent of IAM."

4. "For 50 accounts: gateway endpoints per-VPC (free), interface endpoints centralized in shared VPC (cost), KMS/Secrets per-VPC (security isolation)."

5. "PrivateLink doesn't care about CIDR overlaps. If two VPCs have the same 10.0.0.0/16, they can still communicate via PrivateLink. TGW can't handle this."

---

## References

- [VPC Endpoints Documentation](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html)
- [PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)
- [Endpoint Policies](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html)
- [Centralized Endpoint Architecture](https://docs.aws.amazon.com/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/centralized-access-to-vpc-private-endpoints.html)
- [PrivateLink Pricing](https://aws.amazon.com/privatelink/pricing/)
