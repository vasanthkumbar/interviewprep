# Cross-Account Access - Scenario-Based Interview Questions

---

## Scenario 1: Centralized CI/CD Deploying to 50 Accounts

### Question

> "You have a Shared Services account with CI/CD pipelines. They need to deploy to 50 production and non-production accounts. Design the cross-account access pattern."

### Answer

**Architecture:**

```
Shared Services Account (CI/CD)
│
├── PipelineRole (IAM Role)
│   └── Policy: Allow sts:AssumeRole on DeploymentRole in all 50 accounts
│
├── On each deploy step:
│   1. AssumeRole into target account
│   2. Use temp credentials to deploy
│   3. Credentials expire after 1 hour
│
Target Accounts (50):
├── Prod accounts (20): DeploymentRole-Prod (restrictive permissions)
└── Non-Prod accounts (30): DeploymentRole-NonProd (broader permissions)
```

**Deployment role in production accounts (trust policy):**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::999999999999:role/CICDPipelineRole"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "aws:PrincipalOrgID": "o-abc123",
          "sts:ExternalId": "deploy-prod-2024"
        }
      }
    }
  ]
}
```

**Prod role permissions (restrictive):**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ecs:UpdateService",
        "ecs:DescribeServices",
        "ecs:RegisterTaskDefinition",
        "ecr:GetAuthorizationToken",
        "ecr:BatchGetImage"
      ],
      "Resource": "*"
    }
  ]
}
```

**Non-prod role permissions (broader):**
```json
{
  "Effect": "Allow",
  "Action": [
    "ecs:*",
    "ecr:*",
    "cloudformation:*",
    "lambda:*",
    "s3:*"
  ],
  "Resource": "*"
}
```

**Key design decisions:**
- ExternalId prevents confused deputy if pipeline service is shared
- PrincipalOrgID ensures only roles from our Org can assume
- Different permission scopes per environment (prod = least privilege)
- Deploy roles deployed via CloudFormation StackSets (one template, all accounts)
- Pipeline logs which role session name was used (audit trail via CloudTrail)

| Interviewer Evaluates | Answer Demonstrates |
|----------------------|---------------------|
| Least privilege | Different permissions per environment |
| Security depth | ExternalId + OrgID + specific principal |
| Scalability | StackSets for role deployment, not manual |
| Auditability | RoleSessionName + CloudTrail |

---

## Scenario 2: Shared Data Lake with KMS Encryption

### Question

> "Your analytics team in Account A needs to read encrypted S3 data from 10 application accounts. Each account encrypts with its own KMS key. Design the access pattern."

### Answer

**The triple requirement for cross-account encrypted S3:**

```
To read encrypted S3 cross-account, you need ALL THREE:
1. S3 Bucket Policy: allows GetObject from analytics account
2. KMS Key Policy: allows Decrypt from analytics account
3. IAM Policy (in analytics account): allows both s3:GetObject AND kms:Decrypt
```

**Option A: Resource policies on each source (recommended for read-only):**

Bucket policy in app account:
```json
{
  "Sid": "AllowAnalyticsRead",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::ANALYTICS_ACCOUNT:role/DataLakeReaderRole"
  },
  "Action": ["s3:GetObject", "s3:ListBucket"],
  "Resource": [
    "arn:aws:s3:::app-data-bucket",
    "arn:aws:s3:::app-data-bucket/*"
  ]
}
```

KMS key policy in app account:
```json
{
  "Sid": "AllowAnalyticsDecrypt",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::ANALYTICS_ACCOUNT:role/DataLakeReaderRole"
  },
  "Action": ["kms:Decrypt", "kms:DescribeKey"],
  "Resource": "*"
}
```

IAM policy in analytics account:
```json
{
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": ["arn:aws:s3:::app-*-bucket", "arn:aws:s3:::app-*-bucket/*"]
    },
    {
      "Effect": "Allow",
      "Action": ["kms:Decrypt", "kms:DescribeKey"],
      "Resource": "arn:aws:kms:*:*:key/*"
    }
  ]
}
```

**Option B: Use a shared KMS key (simpler at scale):**

Create one KMS key in a shared account, all apps encrypt with it, analytics account has decrypt access. Reduces key policy management from 10 keys to 1.

**Scaling with PrincipalOrgID:**
```json
{
  "Sid": "AllowOrgRead",
  "Effect": "Allow",
  "Principal": "*",
  "Action": ["s3:GetObject"],
  "Resource": "arn:aws:s3:::data-lake-bucket/*",
  "Condition": {
    "StringEquals": { "aws:PrincipalOrgID": "o-abc123" }
  }
}
```

| Interviewer Evaluates | Answer Demonstrates |
|----------------------|---------------------|
| KMS cross-account complexity | Knows the triple requirement |
| Practical scaling | Shared key option for simplicity |
| Security | Specific principal, not wildcard |

---

## Scenario 3: Security Team Investigation Access

### Question

> "The security team needs to investigate any of 200 accounts at any time. Read-only normally, emergency write access with controls. Design this."

### Answer

**Two-tier access model:**

```
Tier 1: SecurityAuditRole (always available, read-only)
├── Deployed to ALL 200 accounts via StackSets
├── Trust: Audit account + MFA required
├── Permissions: ReadOnlyAccess + SecurityAudit managed policies
└── Usage: day-to-day investigation, no approval needed

Tier 2: BreakGlassRole (emergency only, write access)
├── Deployed to ALL 200 accounts via StackSets
├── Trust: Audit account + MFA + specific break-glass user/role
├── Permissions: AdministratorAccess
├── Controls:
│   ├── CloudTrail alarm on AssumeRole for this role
│   ├── SNS notification to security leadership
│   ├── Session duration: 1 hour max
│   └── Post-incident review mandatory
└── Usage: active incident response, requires justification
```

**SecurityAuditRole trust policy:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::AUDIT_ACCOUNT:root"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "Bool": {"aws:MultiFactorAuthPresent": "true"},
        "StringEquals": {"aws:PrincipalOrgID": "o-abc123"}
      }
    }
  ]
}
```

**BreakGlassRole trust policy:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::AUDIT_ACCOUNT:role/BreakGlassAssumeRole"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "Bool": {"aws:MultiFactorAuthPresent": "true"},
        "NumericLessThan": {"aws:MultiFactorAuthAge": "300"}
      }
    }
  ]
}
```

**CloudWatch alarm on break-glass usage:**
```json
{
  "MetricFilter": {
    "FilterPattern": "{ $.eventName = \"AssumeRole\" && $.requestParameters.roleArn = \"*BreakGlassRole*\" }"
  }
}
```

**Deployment:** CloudFormation StackSets from management account targets all accounts in the Organization. New accounts automatically get both roles.

| Interviewer Evaluates | Answer Demonstrates |
|----------------------|---------------------|
| Layered access model | Read-only default, escalation path for emergencies |
| Audit controls | CloudTrail alarm, SNS, mandatory review |
| Scale | StackSets for consistent deployment |
| MFA enforcement | Conditions on trust policies |

---

## Scenario 4: Transit Gateway vs VPC Sharing

### Question

> "You have 30 microservice accounts. Some services communicate thousands of requests/second, others rarely interact. Should you use Transit Gateway sharing or VPC sharing via RAM?"

### Answer

**Comparison:**

| Factor | Transit Gateway (RAM shared) | VPC Sharing (RAM shared subnets) |
|--------|------------------------------|----------------------------------|
| Latency | Adds ~100-500μs per hop | Same-VPC latency (minimal) |
| Cost | $0.05/hr per attachment + $0.02/GB | Free (no attachment or data charge) |
| Isolation | Full network isolation between VPCs | Shared network space (same VPC) |
| Security boundaries | Security groups per VPC | Security groups per resource |
| Routing control | TGW route tables (who can talk to whom) | All in same VPC can reach each other |
| Scale | 5,000 attachments per TGW | 100 participants per VPC |

**Cost example for 30 accounts:**
- TGW: 30 attachments × $0.05/hr = $1.08/hr = $788/month JUST for attachments (before data)
- VPC sharing: $0/month for the sharing itself

**My recommendation - hybrid approach:**

```
High-communication cluster (10 services):
├── Shared VPC via RAM
├── All in same network = zero data transfer cost, lowest latency
├── Security groups enforce service-to-service access
└── Use for: tightly coupled microservices (same domain)

Low-communication services (20 accounts):
├── Own VPCs connected via Transit Gateway
├── Full network isolation
├── TGW route tables control who talks to whom
└── Use for: independent services, different trust boundaries

Cross-cluster communication:
├── Shared VPC has TGW attachment
├── Independent services reach cluster via TGW
└── Best of both worlds
```

```
┌─────────────────────────────────────────────┐
│  Shared VPC (Network Account owns)           │
│  ├── Subnet-A: Order Service (Account 1)    │
│  ├── Subnet-B: Payment Service (Account 2)  │ ←── high traffic between these
│  ├── Subnet-C: Inventory Service (Account 3)│
│  └── TGW Attachment                         │
└──────────────────────┬──────────────────────┘
                       │ Transit Gateway
┌──────────────────────┼──────────────────────┐
│                      │                       │
▼                      ▼                       ▼
Account-20 VPC    Account-21 VPC         Account-30 VPC
(Reporting)       (Notifications)        (Analytics)
```

**When NOT to use VPC sharing:**
- PCI and non-PCI workloads (need network isolation for compliance)
- Different security classifications
- Teams that need full networking autonomy

| Interviewer Evaluates | Answer Demonstrates |
|----------------------|---------------------|
| Cost awareness | Quantified TGW cost vs free VPC sharing |
| Practical architecture | Hybrid approach, not dogmatic |
| Security trade-offs | Knows VPC sharing reduces isolation |
| Performance thinking | Latency difference matters for high-traffic |

---

## Scenario 5: Unintended Cross-Account Access

### Question

> "A Lambda in Account A is accessing an S3 bucket in Account B with sensitive customer data. Nobody configured this intentionally. How do you investigate and remediate?"

### Answer

**Investigation steps:**

```
Step 1: Check IAM Access Analyzer findings
  aws accessanalyzer list-findings --analyzer-arn <arn> --filter '{"resource": "arn:aws:s3:::sensitive-bucket"}'
  → Shows WHO has access and through what mechanism

Step 2: Check bucket policy
  aws s3api get-bucket-policy --bucket sensitive-bucket
  → Look for: Principal "*", overly broad account trust, missing conditions

Step 3: Check bucket ACLs (legacy)
  aws s3api get-bucket-acl --bucket sensitive-bucket
  → Look for: grants to "AllUsers" or "AuthenticatedUsers"

Step 4: Check Lambda's IAM role
  → What permissions does it have? Does it have s3:* on *?

Step 5: CloudTrail - find the actual access events
  → Filter: eventSource=s3.amazonaws.com, bucketName=sensitive-bucket, userIdentity.accountId=ACCOUNT_A
```

**Likely root causes:**

```
Cause 1: Bucket policy with Principal "*" and no conditions
  → Any authenticated AWS principal can access
  
Cause 2: Bucket policy trusts the entire account (arn:aws:iam::ACCOUNT_A:root)
  → Any role in Account A can access

Cause 3: The Lambda role has s3:* on Resource "*"
  → Combined with a permissive bucket policy = unintended access
```

**Immediate remediation:**
```json
// Fix bucket policy - restrict to specific roles, add OrgID condition
{
  "Sid": "RestrictToSpecificRoles",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::ACCOUNT_B:role/AuthorizedDataRole"
  },
  "Action": ["s3:GetObject"],
  "Resource": "arn:aws:s3:::sensitive-bucket/*",
  "Condition": {
    "StringEquals": {"aws:PrincipalOrgID": "o-abc123"}
  }
}
```

**Prevention via SCP:**
```json
{
  "Sid": "DenyOverlyPermissiveBucketPolicies",
  "Effect": "Deny",
  "Action": "s3:PutBucketPolicy",
  "Resource": "*",
  "Condition": {
    "StringLike": {
      "s3:PolicyPrincipal": "*"
    }
  }
}
```

**Ongoing monitoring:**
- IAM Access Analyzer: continuously scans for external access
- Config Rule: `s3-bucket-public-read-prohibited`
- EventBridge rule: alert when bucket policy changes

| Interviewer Evaluates | Answer Demonstrates |
|----------------------|---------------------|
| Investigation methodology | Systematic: Access Analyzer → policy → CloudTrail |
| Root cause analysis | Multiple possible causes identified |
| Remediation | Fix + prevent recurrence (SCP) |
| Ongoing posture | Continuous monitoring, not one-time fix |
