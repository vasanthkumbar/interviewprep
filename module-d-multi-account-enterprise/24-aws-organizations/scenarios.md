# AWS Organizations - Scenario-Based Interview Questions

---

## Scenario 1: Redesigning a Flat Account Structure

### Question

> "You've joined an enterprise that currently runs 15 applications across 3 AWS accounts - one for dev, one for staging, and one for production. The security team is concerned because a developer accidentally deleted a GuardDuty detector in the production account last month. The finance team can't attribute costs to individual applications. And the networking team says VPC CIDR ranges are overlapping across accounts, causing issues as they try to connect them. How would you redesign this?"

### Answer

**Problem Analysis:**
1. Blast radius too wide - 15 apps sharing 3 accounts means one misconfiguration affects multiple applications
2. No preventive controls - developers can disable security tooling because there are no guardrails above IAM
3. No cost isolation - without account-level separation or strong tagging, cost attribution is guesswork
4. Network conflicts - without centralized CIDR management, teams picked overlapping ranges

**Target-State Architecture:**

```
Management Account (billing only)
│
├── OU: Security
│   ├── Account: Log Archive (centralized CloudTrail, Config, VPC Flow Logs)
│   └── Account: Security Tooling (GuardDuty, Security Hub - delegated admin)
│
├── OU: Infrastructure
│   ├── Account: Network Hub (Transit Gateway, IPAM, DNS)
│   └── Account: Shared Services (CI/CD pipelines, ECR, artifact store)
│
├── OU: Workloads
│   ├── OU: Production (SCP: strict)
│   │   ├── Account: App-A-Prod
│   │   ├── Account: App-B-Prod
│   │   └── ... (one account per application)
│   └── OU: Non-Production (SCP: moderate)
│       ├── Account: App-A-Dev
│       ├── Account: App-B-Dev
│       └── ...
│
└── OU: Sandbox (SCP: aggressive spend limits)
```

**Security fix (deleted GuardDuty):**

SCP attached at Organization Root:
```json
{
  "Sid": "ProtectSecurityTooling",
  "Effect": "Deny",
  "Action": [
    "guardduty:DeleteDetector",
    "securityhub:DisableSecurityHub",
    "config:StopConfigurationRecorder",
    "cloudtrail:StopLogging"
  ],
  "Resource": "*"
}
```

Even an account administrator with `AdministratorAccess` cannot override an SCP.

**Cost fix:** One account per application in production - the AWS bill per account IS the application cost. Supplemented with mandatory tagging via SCP.

**Network fix:** Centralized IPAM in Network Hub account. Teams can't pick CIDRs - they request from IPAM pool and get non-overlapping allocation automatically.

**Migration approach:** Phased over months. Set up structure first, migrate least critical apps first, production last.

---

## Scenario 2: CISO Demands Structural Prevention

### Question

> "Your CISO has raised three urgent concerns: (1) A developer spun up a p4d.24xlarge GPU instance ($32/hr) in non-prod and left it running for a week - $5,400 bill. (2) An application team created resources in ap-southeast-1 but the company has no data processing agreement for that region. (3) Audit found 12 accounts with public S3 buckets containing internal docs. The CISO wants these made structurally impossible. How?"

### Answer

**Issue 1: Expensive instances in non-prod**

SCP on Non-Production OU - allow-list for instance types:
```json
{
  "Sid": "DenyExpensiveInstancesNonProd",
  "Effect": "Deny",
  "Action": "ec2:RunInstances",
  "Resource": "arn:aws:ec2:*:*:instance/*",
  "Condition": {
    "ForAnyValue:StringNotLike": {
      "ec2:InstanceType": [
        "t3.*", "t3a.*", "m5.large", "m5.xlarge",
        "m5.2xlarge", "r5.large", "c5.large", "c5.xlarge"
      ]
    }
  }
}
```

For GPU: only allow in AI Platform OU, blocked everywhere else.

**Issue 2: Unapproved regions**

SCP on Organization Root with `NotAction` (to preserve global services like IAM, Route53, CloudFront):
```json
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
      "aws:RequestedRegion": ["us-east-1", "us-west-2", "eu-west-1", "eu-central-1"]
    }
  }
}
```

Uses `NotAction` not `Action` because global services don't operate in a region.

**Issue 3: Public S3 buckets**

Three layers:
1. SCP preventing removal of S3 Block Public Access
2. Account-level S3 Block Public Access deployed via account baseline (all four settings true)
3. AWS Config auto-remediation for existing public buckets

Timeline: Day 1 apply SCP (prevent new), Day 3 assess existing, Day 5 auto-remediate remaining.

**OU restructuring** to support differentiated policies (AI Platform gets GPU, others don't).

---

## Scenario 3: Merging Two Organizations After Acquisition

### Question

> "Your company acquired a competitor. They have their own AWS Organization with 40 accounts. You need to bring them under your governance. What are the options and what's your recommendation?"

### Answer

**Two options:**

**Option A: Invite accounts into your Organization**
- Remove account from their Org → standalone → invite to your Org
- One account at a time (can't move directly between Orgs)
- Account keeps all resources, account ID unchanged
- RISK: the moment it enters your Org, your SCPs apply immediately

**Option B: Migrate workloads to new accounts in your Org**
- Create fresh accounts in your Org with proper baselines
- Migrate workloads via IaC redeploy
- Cleaner but slower and more effort

**Recommendation:** Option A for most accounts (faster, less disruption), with these safeguards:

1. Create a dedicated "Acquired" OU with RELAXED SCPs initially
2. Audit each account before migration: regions used, services used, instance types
3. Migrate in waves: non-prod first, production last
4. Progressive SCP tightening over 8-12 weeks
5. Network integration via TGW attachment after enrollment

**Critical gotcha:** When removing an account from the source Org:
- It loses all SCP protections from the old Org
- It becomes standalone (brief window of reduced governance)
- Move it into your Org and target OU quickly
- Automate this as a pipeline, not manual clicks

---

## Scenario 4: SCP Causing Production Outage

### Question

> "Your security team pushed a new SCP to the Production OU restricting EC2 instance types. Within minutes, auto-scaling in the payments application fails - it can't launch new instances. Transactions are queuing up. What happened, and how do you fix it immediately and prevent recurrence?"

### Answer

**Root cause:** The SCP restricted instance types, but the payments app's ASG uses an instance type not on the allow-list. SCPs take effect immediately - no propagation delay.

**Immediate fix (minutes):**
```
Option 1: Detach the SCP from the Production OU
  aws organizations detach-policy --policy-id p-abc123 --target-id ou-prod456
  → Takes effect immediately, ASG can scale again

Option 2: Move the affected account to a temporary OU without the SCP
  aws organizations move-account --account-id 111111 --source-parent-id ou-prod --destination-parent-id ou-temp
  → Account escapes the SCP
```

**Why it happened (process failure):**
- SCP was tested in sandbox but sandbox doesn't run the same instance types
- No impact analysis of existing workloads before applying
- No staged rollout (should have gone to one account first, not entire OU)

**Prevention:**
1. **SCP change process**: PR → audit existing resources for conflicts → apply to test OU → apply to one prod account → full OU
2. **Impact assessment script**: Before any SCP, query all accounts in target OU for resources that would be affected
3. **Break-glass role**: Excluded from SCPs via condition, for emergencies
4. **Canary account**: One account in each OU that gets SCP changes first (early warning)

```json
// Break-glass exclusion in SCP
"Condition": {
  "StringNotLike": {
    "aws:PrincipalARN": "arn:aws:iam::*:role/EmergencyBreakGlassRole"
  }
}
```

---

## Scenario 5: Multi-Tenant SaaS Provider Account Strategy

### Question

> "You're architecting for a B2B SaaS platform that serves 50 enterprise customers. Each customer's data must be completely isolated. Some customers require dedicated infrastructure for compliance. How do you structure your AWS Organization?"

### Answer

**Three-tier approach based on isolation requirements:**

```
Management Account
│
├── OU: Platform Infrastructure
│   ├── Account: Platform-Networking
│   ├── Account: Platform-Shared-Services (CI/CD, observability)
│   └── Account: Platform-Security
│
├── OU: Multi-Tenant Pool (shared infrastructure, logical isolation)
│   ├── Account: Pool-Prod-US (hosts customers who accept shared infra)
│   ├── Account: Pool-Prod-EU
│   └── Account: Pool-NonProd
│
├── OU: Dedicated Tenants (customers requiring physical isolation)
│   ├── OU: Customer-A
│   │   ├── Account: CustomerA-Prod
│   │   └── Account: CustomerA-NonProd
│   ├── OU: Customer-B
│   │   ├── Account: CustomerB-Prod
│   │   └── Account: CustomerB-NonProd
│   └── ... (per customer who pays for dedicated)
│
└── OU: Internal
    ├── Account: Internal-Dev
    └── Account: Sandbox
```

**Isolation model:**

| Tier | Isolation | Cost | Customers |
|------|-----------|------|-----------|
| Shared pool | Logical (IAM, encryption, row-level) | Low | Most customers |
| Dedicated account | Physical (separate AWS account) | High | Regulated/enterprise customers |

**SCPs by OU:**
- Dedicated Tenant OU: Region restrictions matching customer's DPA, deny services not in scope, encryption mandatory
- Pool OU: Standard guardrails, cost controls
- Each dedicated customer OU can have CUSTOMER-SPECIFIC SCPs (some need HIPAA, some need EU-only regions)

**Scaling:**
- New shared customer: just onboard in existing pool account
- New dedicated customer: Account Factory spins up their dedicated account from template
- Customer upgrades from shared to dedicated: migrate their data to new dedicated account

**Key insight:** The Organization structure mirrors your pricing tiers and SLA commitments.
