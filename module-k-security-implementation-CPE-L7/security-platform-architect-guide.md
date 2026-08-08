# Security for Platform Architects - Complete Guide

---

## The Three Layers

```
1. IAM (WHO can do WHAT)
2. ENCRYPTION (protect data at rest and in transit)
3. ZERO TRUST (never trust, always verify)
```

---

## 1. IAM - Identity and Access Management

### Two Types of Identity

```
HUMANS (developers, admins, managers):
├── Authenticate via SSO (Entra ID → AWS Identity Center)
├── Get TEMPORARY credentials (8-12 hours, auto-expire)
├── Mapped to IAM ROLES via group membership
├── NEVER have IAM users or long-term access keys
└── MFA enforced

MACHINES (Lambda, EC2, ECS, services):
├── Use IAM ROLES (attached to the service)
├── Get temporary credentials automatically (STS)
├── No passwords, no keys stored anywhere
├── Scoped to LEAST PRIVILEGE
└── Trust policies control WHO can assume the role
```

### Three Types of Policies

```
1. IDENTITY POLICIES (attached to role/user):
   "This role CAN do these things"
   {
     "Effect": "Allow",
     "Action": ["s3:GetObject", "s3:PutObject"],
     "Resource": "arn:aws:s3:::my-bucket/*"
   }

2. RESOURCE POLICIES (attached to resource like S3):
   "This resource ALLOWS these principals"
   {
     "Effect": "Allow",
     "Principal": {"AWS": "arn:aws:iam::123456789012:role/AppRole"},
     "Action": "s3:GetObject",
     "Resource": "arn:aws:s3:::my-bucket/*"
   }

3. SCPs (attached to OU/account - GUARDRAILS):
   "Nobody in this account CAN EVER do these things"
   {
     "Effect": "Deny",
     "Action": ["ec2:RunInstances"],
     "Condition": {
       "StringNotEquals": {"ec2:Region": ["eu-west-1", "eu-west-2"]}
     }
   }
   → Even admin can't override (SCP > everything)
```

### Permission Boundaries

```
WHAT: a CEILING on what a role can ever do, regardless of policy attached.

WHY: teams create their own IAM roles, but can't give themselves admin.

HOW:
├── Create boundary: "Max allowed: S3, DynamoDB, Lambda, CloudWatch"
├── Attach to all roles team creates
├── Even with AdministratorAccess policy attached:
│   boundary limits to S3/DDB/Lambda/CW only
└── Delegation with guardrails

INTERVIEW LINE:
"Permission boundaries let teams self-service IAM without privilege escalation."
```

### Cross-Account Access

```
Account A needs to read S3 in Account B:

OPTION 1: Role assumption (preferred)
├── Account B creates "CrossAccountReadRole"
├── Trust policy: allows Account A's role to assume it
├── Account A: sts:AssumeRole → temporary creds → reads S3
└── Scoped, auditable, temporary

OPTION 2: Resource policy (simpler for S3/KMS/SQS)
├── Account B bucket policy: allows Account A's role GetObject
├── Account A calls S3 directly
└── Simpler but less flexible

YOUR LANDING ZONE:
├── Shared Services: roles other accounts assume
├── Central logging: resource policies on S3 (all accounts push)
├── Security tooling: assumes roles INTO accounts to scan
└── Network hub: shared via RAM
```

### IAM Best Practices (What You Enforce)

```
├── No IAM users. SSO only for humans.
├── No long-term access keys. Temporary credentials only.
├── Least privilege: start zero, add what's needed.
├── Permission boundaries for delegated role creation.
├── SCPs: prevent region sprawl, public S3, disabling CloudTrail.
├── Condition keys: aws:SourceIp, aws:MFAPresent, aws:PrincipalOrgID
├── Tag-based access: "manage only resources tagged Team=yours"
├── Regular access reviews: unused roles → delete after 90 days.
├── CloudTrail: every API call logged.
└── IAM Access Analyzer: finds unintended public/cross-account access.
```

---

## 2. Encryption

### At Rest (Data Stored)

```
EVERYTHING ENCRYPTED. No exceptions.

KMS (Key Management Service):
├── AWS manages encryption engine
├── You control the KEY:
│   ├── AWS-managed key (aws/s3, aws/ebs): AWS manages lifecycle
│   │   └── Fine for most. Can't control who decrypts cross-account.
│   ├── Customer-managed key (CMK): YOU control who uses it
│   │   └── Required for: cross-account, compliance, rotation control
│   └── Customer-provided (SSE-C): you bring own (rare)
├── Key policy: WHO can encrypt/decrypt
├── Rotation: automatic yearly
└── Audit: CloudTrail logs every Encrypt/Decrypt

WHAT'S ENCRYPTED:
├── S3: SSE-S3 (default) or SSE-KMS (your key)
├── EBS: encrypted by default (account-level setting)
├── RDS/Aurora: encrypted at creation (can't add later!)
├── DynamoDB: encrypted by default
├── EFS: encrypted by default
├── Secrets Manager: always encrypted (KMS)
├── CloudWatch Logs: KMS for sensitive logs
└── SQS/SNS: SSE-KMS for messages
```

### In Transit (Data Moving)

```
EVERYTHING TLS 1.2+ minimum:
├── ALB/NLB: HTTPS listeners with ACM certificates
├── API Gateway: HTTPS only (TLS 1.2 minimum)
├── S3: enforce HTTPS via bucket policy:
│   { "Condition": {"Bool": {"aws:SecureTransport": "false"}}, "Effect": "Deny" }
├── RDS: require SSL (rds.force_ssl = 1)
├── VPC traffic: encrypted between AZs (default since 2023)
├── Direct Connect: MACsec (Layer 2) or VPN over DX
├── PrivateLink: encrypted by default (AWS backbone)
└── Kubernetes: mTLS between services (Istio/service mesh)

CERTIFICATES:
├── ACM: free certs, auto-renewed
├── Attach to: ALB, CloudFront, API Gateway
├── Private CA: for internal mTLS
└── Never manage certs manually.
```

### Key Hierarchy (Enterprise)

```
├── Central Security Account:
│   ├── Master keys for shared services
│   ├── Key policies grant specific accounts
│   └── Audit: who decrypted what, when
│
├── Per-Account Keys:
│   ├── Each account has own CMK
│   ├── Only that account can encrypt/decrypt its data
│   └── Rotation: automatic, yearly
│
├── Cross-Account Pattern:
│   ├── Account A encrypts with CMK-A
│   ├── Account B needs to read → granted kms:Decrypt on CMK-A
│   └── Without key access: data is unreadable
│
└── Sharing encrypted AMIs:
    ├── Re-encrypt with customer-managed key (not aws/ebs)
    ├── Grant target account kms:Decrypt + kms:CreateGrant
    └── Common gotcha: forgot key share = "access denied"
```

---

## 3. Zero Trust

### What It Means

```
TRADITIONAL (castle and moat):
├── Inside network = trusted
├── Outside = untrusted
├── On VPN = access everything
└── Problem: attacker inside = lateral movement free

ZERO TRUST:
├── NOTHING trusted by default (inside or outside)
├── Every request must be:
│   ├── Authenticated (who are you?)
│   ├── Authorized (allowed this specific action?)
│   ├── Encrypted (even internal traffic)
│   └── Logged (audit trail)
├── On the network doesn't mean trusted
└── "Never trust, always verify" - every request
```

### How You Apply It (Every Level)

```
NETWORK LEVEL:
├── VPC segmentation: each workload in own VPC
├── Security groups: explicit allow only (default deny)
│   ├── App SG: allows 8080 FROM ALB SG only
│   ├── DB SG: allows 5432 FROM App SG only
│   └── Reference SG IDs, not broad CIDRs
├── TGW route tables: prod can't talk to dev (isolation)
├── Network Firewall: domain filtering on egress
├── PrivateLink: service-to-service (never internet)
└── No instance has internet unless explicitly needed

IDENTITY LEVEL:
├── Short-lived credentials ONLY
├── MFA everywhere
├── Role assumption with conditions:
│   ├── aws:SourceIp (corporate network only)
│   ├── aws:PrincipalOrgID (our org only)
│   ├── aws:MFAPresent (must have MFA)
│   └── aws:RequestedRegion (approved regions)
├── Service-to-service: IAM roles (not shared secrets)
└── Tokens expire: 1 hour automated, 8 hours human

APPLICATION LEVEL:
├── Every API authenticated (JWT/OAuth2)
├── Every API authorized (check per request)
├── Service mesh (Istio): mTLS between microservices
│   ├── Both services present certificates
│   ├── Internal comms encrypted + authenticated
│   └── Compromised service can't impersonate others
├── API Gateway: validates JWT, checks scopes
└── No "internal" endpoints without auth

DATA LEVEL:
├── Encrypted at rest (KMS CMKs per account)
├── Encrypted in transit (TLS 1.2+, mTLS internal)
├── Access logged (CloudTrail, S3 logs)
├── Data classification (labels determine access)
└── Least privilege: app decrypts only its data

DEVICE LEVEL:
├── Managed devices only (MDM enrollment)
├── Device health check before access (patched? encrypted?)
├── Conditional access: unpatched → blocked
└── Corporate laptop required for production access
```

### Zero Trust vs VPN

```
OLD: "Connect to VPN → access everything"
NEW: "Connect to VPN → still need per-service auth"

VPN = highway (network path)
Zero trust = locked doors at every destination
Need BOTH. VPN alone is NOT security.
```

---

## How It All Connects (Landing Zone Security)

```
┌─────────────────────────────────────────────────────────────┐
│ ORGANIZATIONS + SCPs (top-level guardrails)                  │
│ ├── Deny: public S3, disabled CloudTrail, unapproved regions│
│ ├── Deny: root user usage                                    │
│ └── Deny: leaving the organization                           │
└───────────────────────────────┬─────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────┐
│ IDENTITY (Entra ID → AWS Identity Center)                    │
│ ├── SSO for humans (temporary creds, MFA)                    │
│ ├── IAM roles for machines (no keys)                         │
│ ├── Permission boundaries (ceiling on self-service)          │
│ └── Access Analyzer (find unintended access)                 │
└───────────────────────────────┬─────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────┐
│ NETWORK (zero trust at every hop)                            │
│ ├── TGW: route table segmentation (prod != dev != PCI)       │
│ ├── Security groups: SG-to-SG references                     │
│ ├── Network Firewall: egress domain filtering                │
│ ├── PrivateLink: no internet for service-to-service          │
│ └── VPN + conditional access (device health)                 │
└───────────────────────────────┬─────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────┐
│ DATA (encryption everywhere)                                 │
│ ├── KMS CMKs per account (cross-account via key policy)      │
│ ├── TLS 1.2+ in transit (enforced, no exceptions)            │
│ ├── S3: default encryption + deny HTTP                       │
│ ├── RDS/Aurora: encrypted at creation                        │
│ └── Secrets Manager (never in code/config)                   │
└───────────────────────────────┬─────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────┐
│ DETECT & RESPOND                                             │
│ ├── CloudTrail: every API call (all accounts, all regions)   │
│ ├── GuardDuty: threat detection (unusual patterns)           │
│ ├── Security Hub: aggregated findings                        │
│ ├── Config: compliance rules (encryption on? SGs open?)      │
│ ├── Wiz: CSPM - misconfiguration scanning                   │
│ └── Alerts → SIEM → on-call → incident response             │
└─────────────────────────────────────────────────────────────┘
```

---

## Security Services You Must Know

```
| Service        | What It Does                          | Your Use                       |
|----------------|---------------------------------------|--------------------------------|
| IAM            | Who can do what                       | Roles, policies, boundaries    |
| KMS            | Encryption key management             | CMKs, rotation, cross-account  |
| Secrets Mgr    | Store/rotate secrets                  | DB passwords, API keys         |
| CloudTrail     | Audit ALL API calls                   | Compliance, forensics          |
| GuardDuty      | Threat detection (ML)                 | Compromised creds, crypto mining|
| Security Hub   | Aggregated findings                   | Single pane across accounts    |
| Config         | Resource compliance rules             | "Is encryption on?"            |
| Inspector      | Vulnerability scanning                | CVE detection (EC2, Lambda, ECR)|
| WAF            | Web app firewall                      | Protect ALBs from attacks      |
| Shield         | DDoS protection                       | Automatic or advanced          |
| Macie          | PII detection in S3                   | Find credit cards, SSNs        |
| Access Analyzer| Find unintended access                | "This S3 is public"            |
| Wiz (3rd party)| CSPM                                  | Misconfig scanning             |
```

---

## 5 Scenario Q&As

```
Q: "An S3 bucket was made public accidentally. How do you prevent?"
A: "Three layers: SCP at OU denying s3:PutBucketPolicy with public principal,
    account-level S3 Block Public Access (all four true), and Config rule
    alerting if any bucket becomes public. Belt and suspenders."

Q: "Developer needs production database access. How?"
A: "No direct access. Read replica with IAM auth or Session Manager port
    forwarding. Temporary, audited, no permanent credentials. Sensitive
    queries through a bastion Lambda with logging."

Q: "How do you handle application secrets?"
A: "Secrets Manager with auto-rotation. Apps retrieve at runtime via IAM role.
    Never in code, never in env vars plain text. ECS: 'secrets' field.
    Lambda: fetched at init. K8s: External Secrets Operator syncs from SM."

Q: "How do you enforce encryption across 300 accounts?"
A: "SCP denying unencrypted resource creation. Config rules detecting
    non-compliance. Default encryption at account level. Terraform modules
    with encryption built-in (can't skip). Monthly Security Hub report."

Q: "Incident response for compromised access key?"
A: "GuardDuty alerts on unusual API usage. Automated: Lambda disables key
    immediately, notifies security, snapshots instance. Then: CloudTrail
    investigation (what did they do), contain (revoke sessions, rotate creds),
    remediate (patch exposure), post-mortem (how did key leak)."
```

---

## Interview One-Liner

> "Security in my architecture: IAM with zero long-term credentials and permission boundaries for self-service, KMS encryption everywhere with per-account CMKs, network segmentation via TGW route tables and SG-to-SG references, and zero-trust - every service authenticates every request even internally. Detection: CloudTrail, GuardDuty, Config, Security Hub across 300 accounts. SCPs as the ultimate guardrail even admins can't bypass."
