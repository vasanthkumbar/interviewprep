# IAM Deep Dive - Scenarios

## Scenario 1: Developer Can't Access S3 Bucket in Another Account

> "Developer's Lambda in Account A returns AccessDenied when reading S3 bucket in Account B. Both teams say permissions are correct. Diagnose."

**Answer:**
```
Cross-account S3 access requires BOTH sides to allow:

Check 1: Lambda's IAM role (Account A)
├── Does it have s3:GetObject on arn:aws:s3:::bucket-in-B/*? 
└── If missing: add to Lambda's execution role

Check 2: S3 bucket policy (Account B)
├── Does it allow Account A's Lambda role?
├── Principal: arn:aws:iam::ACCOUNT_A:role/LambdaRole
└── If missing: add to bucket policy

Check 3: Is bucket encrypted with KMS?
├── If yes: Lambda role also needs kms:Decrypt on the key
├── AND: key policy must allow Account A's role
└── This is the MOST MISSED step (triple requirement)

Check 4: SCP blocking?
├── Is there an SCP on Account A blocking s3:GetObject to external buckets?
├── Is there a VPC endpoint policy restricting which buckets are accessible?
└── Either could silently deny even with correct IAM + bucket policy

Check 5: VPC endpoint policy (if Lambda is in VPC)
├── S3 endpoint policy might restrict to company-owned buckets only
└── Account B's bucket must be allowed in endpoint policy

Most common cause: KMS key policy not granting cross-account decrypt.
```

## Scenario 2: How to Implement Least Privilege for 50 Teams

> "50 application teams need AWS access. How do you ensure least privilege without being a bottleneck (platform team can't review every IAM change)?"

**Answer:**
```
Pattern: Permission Boundaries + delegated IAM

Platform team:
├── Creates permission boundary: "max allowed for any role in this account"
│   ├── Allows: ecs:*, ecr:*, s3:*, lambda:*, cloudwatch:*, logs:*
│   ├── Denies: iam:CreateUser, organizations:*, account-level changes
│   └── Attached as boundary on all roles
│
├── Creates deploy role for each team's CI/CD:
│   ├── Can create roles/policies WITHIN boundary
│   ├── Can't create roles WITHOUT boundary attached
│   ├── Can't modify the boundary itself
│   └── Team has freedom within guardrails

App team:
├── Creates their own roles via IaC (Terraform)
├── Scoped to their resources (their S3 buckets, their ECS services)
├── Boundary prevents them from exceeding max permissions
└── Platform team doesn't need to review (boundary is the guardrail)

Result:
├── Teams move fast (create their own roles)
├── Security maintained (boundary caps max permissions)
├── Platform team not bottleneck (set boundary once, not per-request)
└── Audit: any role without boundary = Config rule violation → alert
```

## Scenario 3: Incident - Stolen Credentials Being Used

> "CloudTrail shows API calls from an IAM role's temporary credentials, but the calls are from an IP outside your corporate network. Credentials may be stolen. What do you do?"

**Answer:**
```
Immediate (minutes):
├── Revoke the role's active sessions:
│   aws iam put-role-policy --role-name ROLE --policy-name DenyAll \
│     --policy-document '{"Statement":[{"Effect":"Deny","Action":"*","Resource":"*","Condition":{"DateLessThan":{"aws:TokenIssueTime":"NOW"}}}]}'
│   (denies all actions for tokens issued before now)
├── This invalidates all existing temporary credentials
└── New credentials issued after this policy = unaffected

Investigation:
├── CloudTrail: what did the attacker do? (filter by role + IP)
├── How were creds stolen? (SSRF? Exposed env var? Leaked logs?)
├── What was accessed? (data exfiltration check)
└── What was modified? (resource changes, backdoor roles?)

Remediation:
├── Fix the vector (patch SSRF, rotate secrets, fix exposure)
├── Remove the deny policy (after confirming new creds are safe)
├── Enable IMDSv2 if SSRF (prevents metadata credential theft)
├── Add IP condition on role: aws:SourceIp must be corporate range
└── Alert: CloudTrail alarm on AssumeRole from unexpected IPs

Prevention:
├── IMDSv2 required (SCP enforced) - prevents SSRF credential theft
├── Short session durations (1 hour, not 12)
├── VPC endpoint condition: requests must come from VPC endpoint
└── IP condition: restrict to known CIDR ranges where applicable
```

## Scenario 4: Service Account Needs Access to 100 S3 Buckets Across 20 Accounts

> "A central analytics service needs to read from 100 S3 buckets spread across 20 accounts. How do you design the IAM without maintaining 100 bucket ARNs in the policy?"

**Answer:**
```
Option 1: Wildcard + naming convention
├── All analytics buckets named: analytics-*
├── IAM policy: Resource: "arn:aws:s3:::analytics-*/*"
├── Pro: simple, one policy covers all
├── Con: any bucket named analytics-* is accessible (naming = security boundary)

Option 2: Resource tag-based (ABAC)
├── Tag all buckets: "AccessLevel": "analytics-read"
├── IAM policy condition: s3:ResourceTag/AccessLevel = analytics-read
├── Pro: decoupled from naming, tag-based
├── Con: S3 doesn't support tag-based access in all actions

Option 3: Organization-wide bucket policy pattern
├── Each bucket has policy: allow analytics role IF PrincipalOrgID matches
├── Analytics role: broad s3:GetObject + s3:ListBucket
├── Bucket policy restricts WHICH roles (not role restricting which buckets)
├── Pro: scalable, bucket owner controls access
└── Con: requires bucket policy on each bucket (deploy via baseline)

Option 4: S3 Access Points (modern)
├── Each bucket creates an access point for analytics
├── Access point policy: allows the analytics role
├── Analytics role: accesses via access point ARN (not bucket ARN)
├── Pro: per-team access without complex bucket policies
└── Best for: multi-team access to shared data

Recommendation: Option 3 for enterprise (bucket policy with PrincipalOrgID).
Analytics role is broad, bucket owner decides who gets access via bucket policy.
```

## Scenario 5: Audit Shows 200 Unused IAM Roles Across Organization

> "IAM Access Analyzer shows 200 roles haven't been used in 90+ days. Security wants them removed. How do you safely clean up?"

**Answer:**
```
Process (don't just delete):

Phase 1: Identify (what are they?)
├── IAM Access Analyzer: last activity per role
├── CloudTrail: last AssumeRole event per role
├── Categorize:
│   ├── Service roles (ECS, Lambda, EC2): app might be dormant not dead
│   ├── Human roles (SSO generated): probably safe to remove
│   ├── CI/CD roles: pipeline might be disabled not deleted
│   └── Cross-account roles: other account might use infrequently

Phase 2: Notify (don't surprise anyone)
├── For each role: identify owner (tag: Team, or account owner)
├── Send notification: "this role unused 90 days, will be disabled in 14 days"
├── If owner responds: keep (update last-reviewed tag)
└── If no response after 14 days: proceed

Phase 3: Disable (don't delete yet)
├── Attach deny-all inline policy (disables without deleting)
├── Wait 30 days
├── If anything breaks: team will report → quick fix: remove deny policy
└── If nothing breaks after 30 days: safe to delete

Phase 4: Delete
├── Delete role (after 30-day disable period)
├── Log: which roles deleted, by whom, when
└── Retain: CloudTrail shows deletion (audit trail)

Automation:
├── Lambda runs monthly: finds roles unused > 90 days
├── Auto-notifies owners
├── Auto-disables after 14 days no response
├── Auto-deletes after 30 days disabled
└── Dashboard: "role hygiene score" per account
```
