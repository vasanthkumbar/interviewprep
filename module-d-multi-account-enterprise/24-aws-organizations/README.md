# Topic 24: AWS Organizations - OUs, SCPs, Consolidated Billing

---

## What It Is & Why It Matters

AWS Organizations is the service that lets an enterprise manage hundreds or thousands of AWS accounts as a single unit. At enterprise scale (global payments, regulated, thousands of developers), you don't run everything in one account. You use a multi-account strategy to isolate workloads, enforce security boundaries, and manage costs.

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

SCPs are the most important governance mechanism in Organizations. They don't grant permissions - they set the maximum boundary of what's allowed.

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

SCPs attached at a higher level cascade down to all child OUs and accounts. They are cumulative.

### Critical SCP Behaviors

- SCPs NEVER affect the management account (major security consideration)
- SCPs don't affect service-linked roles (AWS services still function)
- SCPs take effect IMMEDIATELY when attached - no propagation delay
- Maximum 5 SCPs per OU
- Maximum 5,120 characters per SCP policy
- SCP evaluated on EVERY AWS API call

### Common SCP Patterns

**Region Restriction:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyUnapprovedRegions",
      "Effect": "Deny",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": [
            "us-east-1",
            "us-west-2",
            "eu-west-1"
          ]
        }
      }
    }
  ]
}
```

**Protect Security Tooling:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyDisablingSecurityServices",
      "Effect": "Deny",
      "Action": [
        "guardduty:DeleteDetector",
        "guardduty:DisassociateFromMasterAccount",
        "securityhub:DisableSecurityHub",
        "config:StopConfigurationRecorder",
        "cloudtrail:StopLogging",
        "cloudtrail:DeleteTrail"
      ],
      "Resource": "*"
    }
  ]
}
```

**Prevent Leaving Organization:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyLeaveOrg",
      "Effect": "Deny",
      "Action": "organizations:LeaveOrganization",
      "Resource": "*"
    }
  ]
}
```

**Enforce Tagging:**
```json
{
  "Sid": "EnforceTagging",
  "Effect": "Deny",
  "Action": [
    "ec2:RunInstances",
    "rds:CreateDBInstance",
    "lambda:CreateFunction"
  ],
  "Resource": "*",
  "Condition": {
    "Null": {
      "aws:RequestTag/CostCenter": "true"
    }
  }
}
```

---

## Consolidated Billing

All accounts in an Organization get a single bill through the management account.

**Benefits:**
- Volume discounts: S3, EC2, etc. aggregate usage across all accounts for tiered pricing
- RI/Savings Plan sharing: Purchased in one account, applies to matching usage in another (unless disabled)
- Cost allocation tags: Tag resources across accounts, filter bill by team/project/environment
- AWS Credits: Applied at the organization level

**Real example:**
- Account A uses 50TB S3, Account B uses 80TB S3
- Together = 130TB → hits cheaper pricing tier than either individually

---

## Real-World Enterprise Architecture

```
Management Account (billing only, no workloads)
│
├── OU: Security & Governance
│   ├── Account: Security Tooling (Security Hub, GuardDuty delegated admin)
│   ├── Account: Log Archive (centralized CloudTrail, VPC Flow Logs)
│   └── Account: Audit (read-only access for compliance team)
│
├── OU: Infrastructure
│   ├── Account: Network Hub (Transit Gateway, Direct Connect, DNS)
│   ├── Account: Shared Services (CI/CD, artifact repos, container registry)
│   └── Account: Identity (SSO, directory services)
│
├── OU: Workloads
│   ├── OU: Payments
│   │   ├── OU: Prod → Account: payments-prod-us, payments-prod-eu
│   │   └── OU: Non-Prod → Account: payments-dev, payments-staging
│   ├── OU: Fraud Detection
│   │   ├── OU: Prod → Account: fraud-prod
│   │   └── OU: Non-Prod → Account: fraud-dev
│   └── OU: AI Platform
│       ├── OU: Prod → Account: bedrock-prod, ai-services-prod
│       └── OU: Non-Prod → Account: bedrock-dev, ai-sandbox
│
├── OU: Sandbox (developers experimenting, hard spend limits)
│
└── OU: Suspended (accounts being decommissioned)
```

**Design rationale:**
- Security accounts isolated - compromising a workload doesn't touch security tooling
- Network hub centralized - one place controls all connectivity
- Workloads separated by domain AND environment - blast radius minimized
- Sandbox has aggressive SCPs: spend limits, no production data access

---

## Architecture Decisions & Trade-Offs

| Decision | Option A | Option B | Guidance |
|----------|----------|----------|----------|
| Account per app vs per team | One account per application | One account per team (multiple apps) | Per-app for production (isolation). Per-team for dev (simplicity). |
| Flat OUs vs nested OUs | 2 levels deep max | 4-5 levels | Keep shallow. Deep nesting makes SCP debugging painful. |
| SCP strategy | Deny-list (allow all, deny bad things) | Allow-list (deny all, allow good things) | Deny-list is more practical at scale. Allow-list is safer but brittle. |
| Management account usage | Run nothing | Run billing/org tools | NEVER run workloads. Cannot have SCPs applied to it. |

---

## How It Works in Practice (IaC)

SCPs and accounts are ALWAYS managed via IaC in enterprise:

```
Architect writes/modifies SCP in Git repo
    ↓
Pull request → peer review by security team
    ↓
Merge to main
    ↓
CI/CD pipeline triggers
    ↓
Terraform applies SCP changes
    ↓
SCP is immediately effective
```

**Terraform example:**
```hcl
resource "aws_organizations_policy" "deny_security_changes" {
  name    = "deny-security-service-changes"
  type    = "SERVICE_CONTROL_POLICY"
  content = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid      = "DenySecurityChanges"
        Effect   = "Deny"
        Action   = [
          "guardduty:DeleteDetector",
          "securityhub:DisableSecurityHub",
          "config:StopConfigurationRecorder"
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

---

## References

- [AWS Organizations User Guide](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html)
- [SCP Best Practices & Strategies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_strategies.html)
- [Organizing Your AWS Environment (Whitepaper)](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html)
- [Well-Architected Security Pillar: Multi-Account](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/aws-account-management-and-separation.html)
- [SCP Examples Repository](https://github.com/hashishrajan/aws-scp-best-practice-policies)
