# Topic 24: AWS Organizations - OUs, SCPs, Consolidated Billing

## Table of Contents
- [What It Is & Why It Matters](#what-it-is--why-it-matters)
- [Core Components](#core-components)
- [Service Control Policies Deep Dive](#service-control-policies-scps---deep-dive)
- [SCP Real-Time Behavior](#how-scps-work-in-real-time)
- [Consolidated Billing](#consolidated-billing)
- [Enterprise Architecture Pattern](#real-world-enterprise-architecture)
- [Account Creation & Vending](#how-accounts-get-created-in-practice)
- [IPAM & Network Integration](#ipam-and-network-integration)
- [Architecture Decisions](#architecture-decisions--trade-offs)
- [IaC Implementation](#how-it-works-in-practice-iac)
- [Interview-Ready Talking Points](#interview-ready-talking-points)
- [References](#references)

---

## What It Is & Why It Matters

AWS Organizations is the service that lets an enterprise manage hundreds or thousands of AWS accounts as a single unit. At enterprise scale (global payments, regulated, thousands of developers), you don't run everything in one account. You use a **multi-account strategy** to isolate workloads, enforce security boundaries, and manage costs.

Think of it like a corporate structure: one parent company (the management account) with business units (OUs) and individual teams/applications (member accounts).

---

## Core Components

```
Management Account (Root)
│
├── Organization Root
│   ├── OU: Security
│   │   ├── Account: Log Archive
│   │   └── Account: Security Tooling
│   │
│   ├── OU: Infrastructure
│   │   ├── Account: Networking Hub
│   │   └── Account: Shared Services
│   │
│   ├── OU: Workloads
│   │   ├── OU: Production
│   │   │   ├── Account: Payments-Prod
│   │   │   └── Account: Fraud-Prod
│   │   ├── OU: Non-Production
│   │   │   ├── Account: Payments-Dev
│   │   │   └── Account: Fraud-Dev
│   │
│   ├── OU: Sandbox
│   │   └── Account: Developer Experiments
│   │
│   └── OU: Suspended
│       └── (Decommissioned accounts)
```

| Concept | What It Does |
|---------|-------------|
| Management Account | The root account that creates the Organization. Holds billing. Should NOT run workloads. |
| Organizational Units (OUs) | Logical groupings of accounts. OUs can be nested (up to 5 levels deep). |
| Service Control Policies (SCPs) | Permission guardrails attached to OUs or accounts. They RESTRICT what actions are possible. |
| Consolidated Billing | All accounts bill to the management account. Enables volume discounts and cost visibility. |
| Delegated Administrator | Allows a member account to manage a service (e.g., Security Hub) without using the management account. |

---

## Service Control Policies (SCPs) - Deep Dive

SCPs are the **most important governance mechanism** in Organizations. They don't grant permissions - they set the **maximum boundary** of what's allowed.

### How SCPs Work

```
Effective Permission = IAM Policy ∩ SCP

If IAM says "Allow s3:*" but SCP says "Deny s3:DeleteBucket"
→ Result: User CANNOT delete buckets, regardless of their IAM policy
```

### SCP Inheritance

```
Root (SCP: FullAWSAccess)
│
├── OU: Production (SCP: DenyDeleteResources, DenyRegionOutsideAllowed)
│   └── Account: Payments-Prod (inherits BOTH SCPs from above)
│       → This account cannot delete resources AND cannot use unapproved regions
```

SCPs attached at a higher level **cascade down** to all child OUs and accounts. They are cumulative.

### Critical SCP Behaviors

| Behavior | Detail |
|----------|--------|
| No propagation delay | SCPs are effective the moment they're attached |
| No agent needed | Unlike Config rules, SCPs work at the API level |
| Evaluated on every API call | Every AWS API call checks: IAM ∩ SCP = allowed? |
| Don't affect management account | SCPs NEVER restrict the management account |
| Don't affect service-linked roles | AWS service-linked roles bypass SCPs (by design) |
| Max 5 SCPs per OU | Forces consolidation of policies |
| Max 5,120 characters per SCP | You WILL hit this - be concise |

### Common SCP Patterns

**Pattern 1: Region Restriction**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyUnapprovedRegions",
      "Effect": "Deny",
      "NotAction": [
        "iam:*", "organizations:*", "route53:*",
        "cloudfront:*", "support:*", "sts:*",
        "budgets:*", "waf:*", "wafv2:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": ["us-east-1", "us-west-2", "eu-west-1"]
        }
      }
    }
  ]
}
```
Uses `NotAction` because global services (IAM, Route53, CloudFront) don't operate in a specific region. Denying by region would break them.

**Pattern 2: Protect Security Tooling**
```json
{
  "Sid": "DenyDisablingSecurityServices",
  "Effect": "Deny",
  "Action": [
    "guardduty:DeleteDetector",
    "securityhub:DisableSecurityHub",
    "config:StopConfigurationRecorder",
    "cloudtrail:StopLogging",
    "cloudtrail:DeleteTrail"
  ],
  "Resource": "*",
  "Condition": {
    "StringNotLike": {
      "aws:PrincipalARN": "arn:aws:iam::*:role/SecurityBreakGlassRole"
    }
  }
}
```
The break-glass exclusion is critical - security team needs an escape hatch for emergencies.

**Pattern 3: Enforce Tagging**
```json
{
  "Sid": "EnforceTagging",
  "Effect": "Deny",
  "Action": ["ec2:RunInstances", "rds:CreateDBInstance", "lambda:CreateFunction"],
  "Resource": "*",
  "Condition": {
    "Null": { "aws:RequestTag/CostCenter": "true" }
  }
}
```

**Pattern 4: Restrict Instance Types (Non-Prod)**
```json
{
  "Sid": "DenyExpensiveInstances",
  "Effect": "Deny",
  "Action": "ec2:RunInstances",
  "Resource": "arn:aws:ec2:*:*:instance/*",
  "Condition": {
    "ForAnyValue:StringNotLike": {
      "ec2:InstanceType": ["t3.*", "t3a.*", "m5.large", "m5.xlarge", "c5.large", "c5.xlarge"]
    }
  }
}
```

**Pattern 5: Prevent Leaving Organization**
```json
{
  "Sid": "DenyLeaveOrg",
  "Effect": "Deny",
  "Action": "organizations:LeaveOrganization",
  "Resource": "*"
}
```

---

## How SCPs Work in Real Time

### Is it Manual or IaC?

**Always IaC in enterprise.** SCPs are managed as code in a Git repository:

```
Architect writes/modifies SCP in Git repo
    ↓
Pull request → peer review by security team
    ↓
Merge to main branch
    ↓
CI/CD pipeline triggers
    ↓
Pipeline assumes role in Management Account
    ↓
Terraform applies SCP changes
    ↓
SCP is immediately effective (no deployment delay)
```

### Real-Time Behavior

```
BEFORE SCP is attached:
  Developer calls: aws guardduty delete-detector --detector-id xyz
  Result: ✅ Success (if IAM allows it)

AFTER SCP is attached (IMMEDIATELY, no delay):
  Developer calls: aws guardduty delete-detector --detector-id xyz
  Result: ❌ Access Denied

  Even with IAM policy: "Effect": "Allow", "Action": "*"
  The SCP OVERRIDES at a higher level.
```

### The Break-Glass Pattern

```
Normal day: Nobody can delete GuardDuty detectors
Emergency: Security team assumes BreakGlassRole 
           → SCP condition excludes this role
           → Can take action
           → CloudTrail alarm fires
           → Post-incident review mandatory
```

---

## Consolidated Billing

All accounts in an Organization get a single bill through the management account.

### Benefits

| Benefit | How It Works |
|---------|-------------|
| Volume discounts | S3, EC2 aggregate usage across all accounts for tiered pricing |
| RI/Savings Plan sharing | Purchased in one account, applies to matching usage in another |
| Cost allocation tags | Tag resources across accounts, filter bill by team/project/env |
| AWS Credits | Applied at the organization level |

### Real-World Example

```
Account A uses 50TB S3 storage
Account B uses 80TB S3 storage
─────────────────────────────────
Together = 130TB → hits cheaper pricing tier than either individually
Savings: ~15-20% vs. separate billing
```

---

## Real-World Enterprise Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│  Management Account (billing only, NO workloads)                     │
└──────────────────────────────────┬──────────────────────────────────┘
                                   │
        ┌──────────────────────────┼───────────────────────────┐
        ▼                          ▼                           ▼
┌───────────────────┐  ┌─────────────────────┐  ┌──────────────────────┐
│ OU: Security      │  │ OU: Infrastructure  │  │ OU: Workloads        │
│                   │  │                     │  │                      │
│ • Log Archive     │  │ • Network Hub       │  │ ┌─ OU: Production   │
│   (immutable logs)│  │   (TGW, DX, DNS)    │  │ │  • Payments-Prod  │
│                   │  │                     │  │ │  • Fraud-Prod     │
│ • Security Tooling│  │ • Shared Services   │  │ │  • AI-Prod        │
│   (GuardDuty,     │  │   (CI/CD, ECR)      │  │ └─ OU: Non-Prod    │
│    SecurityHub)   │  │                     │  │    • Payments-Dev   │
│                   │  │ • Identity          │  │    • Fraud-Dev      │
│ • Audit           │  │   (SSO, directory)  │  │                      │
│   (read-only all) │  │                     │  │ OU: Sandbox          │
└───────────────────┘  └─────────────────────┘  └──────────────────────┘
```

### Design Rationale

```
Why this structure:
├── Security isolated → compromising a workload can't touch security tooling
├── Network centralized → one place controls ALL connectivity
├── Workloads by domain AND environment → minimized blast radius
├── Sandbox aggressive SCPs → spend limits, no production data
└── Suspended OU → decommissioned accounts parked here (SCPs deny all)
```

---

## How Accounts Get Created in Practice

### The Enterprise Account Vending Machine

```
Developer submits request (ServiceNow/Jira/internal portal)
    ↓
Approval workflow (manager + security + finance)
    ↓
Pipeline triggers (CodePipeline / GitHub Actions / Step Functions)
    ↓
Terraform executes:
    1. Create account in correct OU
    2. Wait for account to be ready
    3. Assume role into new account
    4. Deploy baseline:
       ├── VPC (CIDR from IPAM)
       ├── TGW attachment
       ├── IAM roles (SSO access, service roles)
       ├── Security tooling (GuardDuty, SecurityHub, Config)
       ├── CloudTrail (org trail handles this)
       ├── DNS configuration
       └── Default EBS encryption
    5. Register in CMDB
    6. Notify team via Slack
    ↓
Developer gets SSO access to fully configured account
(Total time: 15-30 minutes, zero manual steps)
```

### Account Factory Options

| Option | Interface | Language | Best For |
|--------|-----------|----------|----------|
| Service Catalog (Control Tower) | GUI portal | CloudFormation | Simple orgs, quick start |
| AFT (Account Factory for Terraform) | Git repos + pipeline | Terraform | Enterprise scale, complex baselines |
| Custom pipeline | Custom automation | Any IaC | Maximum flexibility |

---

## IPAM and Network Integration

### The Problem IPAM Solves

```
Without IPAM:
  Team A: "I'll use 10.0.1.0/24"
  Team B: "I'll use 10.0.1.0/24"  ← CONFLICT!
  Team C: "I'll use 172.16.0.0/16" ← overlaps with on-prem!

With IPAM:
  Team A requests /20 → gets 10.1.0.0/20 (auto-allocated)
  Team B requests /20 → gets 10.1.16.0/20 (guaranteed non-overlapping)
  On-prem range 172.16.0.0/16 → marked as excluded, never allocated
```

### IPAM Pool Hierarchy

```
Top-level pool: 10.0.0.0/8
├── Regional pool: us-east-1 → 10.1.0.0/16
│   ├── Prod pool: 10.1.0.0/17 (allocates /20s to prod accounts)
│   │   ├── 10.1.0.0/20 → App-A-Prod ✓
│   │   ├── 10.1.16.0/20 → App-B-Prod ✓
│   │   └── (next: 10.1.32.0/20)
│   └── Non-Prod pool: 10.1.128.0/17 (allocates /22s - smaller)
├── Regional pool: eu-west-1 → 10.2.0.0/16
└── Reserved: 10.100.0.0/16 (on-premises, excluded)
```

### How New Account Gets Network

```
Network Hub Account                    New Account
┌────────────────────┐                ┌─────────────────────────┐
│ Transit Gateway    │ ←── RAM ──→   │ 1. Accept RAM share     │
│ IPAM Pool          │ ←── RAM ──→   │ 2. Get CIDR from IPAM   │
└────────────────────┘                │ 3. Create VPC           │
                                      │ 4. Attach to TGW        │
                                      │ 5. Update route tables  │
                                      └─────────────────────────┘

Result:
  App-A VPC (10.1.0.0/20) ←→ Transit Gateway ←→ App-B VPC (10.1.16.0/20)
                                     ↕
                              Network Hub VPC
                                     ↕
                              Direct Connect → On-Premises
```

---

## Architecture Decisions & Trade-Offs

| Decision | Option A | Option B | Guidance |
|----------|----------|----------|----------|
| Account per app vs per team | One account per application | One account per team | Per-app for prod (isolation + cost clarity). Per-team for dev (simpler). |
| Flat OUs vs nested | 2 levels deep | 4-5 levels | Keep shallow (2-3). Deep nesting makes SCP debugging painful. |
| SCP strategy | Deny-list (allow all, deny bad) | Allow-list (deny all, allow good) | Deny-list is practical at scale. Allow-list is safer but brittle. |
| Management account | Run nothing | Run billing tools | NEVER run workloads. SCPs can't protect it. |
| GPU/expensive instances | Block everywhere | Allow with conditions | Block by default. Allow only in specific OUs (AI Platform) via SCP exceptions. |
| Region strategy | Allow all | Restrict to approved only | Always restrict. New regions go through governance (legal DPA review first). |

---

## How It Works in Practice (IaC)

### Terraform - Creating an SCP

```hcl
resource "aws_organizations_policy" "deny_security_changes" {
  name        = "deny-security-service-changes"
  description = "Prevent disabling security tooling in all accounts"
  type        = "SERVICE_CONTROL_POLICY"

  content = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid      = "DenySecurityChanges"
        Effect   = "Deny"
        Action   = [
          "guardduty:DeleteDetector",
          "securityhub:DisableSecurityHub",
          "config:StopConfigurationRecorder",
          "cloudtrail:StopLogging"
        ]
        Resource = "*"
        Condition = {
          StringNotLike = {
            "aws:PrincipalARN" = "arn:aws:iam::*:role/SecurityBreakGlassRole"
          }
        }
      }
    ]
  })
}

resource "aws_organizations_policy_attachment" "prod" {
  policy_id = aws_organizations_policy.deny_security_changes.id
  target_id = aws_organizations_organizational_unit.production.id
}
```

### Terraform - Creating an Account

```hcl
resource "aws_organizations_account" "app_x_prod" {
  name      = "app-x-prod"
  email     = "aws+app-x-prod@company.com"
  parent_id = aws_organizations_organizational_unit.prod.id
  role_name = "OrganizationAccountAccessRole"

  tags = {
    CostCenter  = "payments-team"
    Environment = "production"
    Application = "app-x"
  }
}
```

---

## Interview-Ready Talking Points

1. "Account boundaries are security and blast-radius boundaries. One misconfiguration affects one app, not fifteen."

2. "SCPs are the ceiling IAM cannot break through. They're preventive - the action never happens, rather than detecting it after the fact."

3. "Management account is sacred - billing only, no workloads. It can't have SCPs applied to it, so it's the highest-risk account."

4. "Everything via IaC - SCPs live in Git, reviewed via PR, deployed via pipeline. Manual console changes are a process failure."

5. "IPAM eliminates IP conflicts by design. Teams don't pick CIDRs - they request from a pool and get guaranteed non-overlapping allocations."

---

## References

- [AWS Organizations User Guide](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html)
- [SCP Best Practices & Strategies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_strategies.html)
- [Organizing Your AWS Environment (Whitepaper)](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html)
- [Well-Architected Security Pillar: Multi-Account](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/aws-account-management-and-separation.html)
- [SCP Examples Repository](https://github.com/hashishrajan/aws-scp-best-practice-policies)
- [VPC IPAM User Guide](https://docs.aws.amazon.com/vpc/latest/ipam/what-it-is-ipam.html)
- [AWS RAM User Guide](https://docs.aws.amazon.com/ram/latest/userguide/what-is.html)
