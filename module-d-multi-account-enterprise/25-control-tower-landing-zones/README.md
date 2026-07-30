# AWS Control Tower & Landing Zones

## Table of Contents
- [What It Is & Why It Matters](#1-what-it-is--why-it-matters)
- [What Control Tower Deploys](#2-what-control-tower-deploys)
- [Architecture Diagram](#3-architecture-diagram)
- [Guardrails (Controls)](#4-guardrails-controls)
- [Log Archive Account](#5-log-archive-account-deep-dive)
- [Audit Account](#6-audit-account-deep-dive)
- [Landing Zone Customization](#7-landing-zone-customization)
- [Account Factory Deep Dive](#8-account-factory-deep-dive)
- [Lifecycle Events](#9-control-tower-lifecycle-events)
- [Landing Zone Updates & Drift](#10-landing-zone-updates--drift)
- [Architecture Decisions](#11-architecture-decisions)
- [Interview-Ready Talking Points](#12-interview-ready-talking-points)
- [References](#13-references)

---

## Study Guide for Principal Platform Architect Interview

---

## 1. What It Is & Why It Matters

### The Landing Zone Concept

A **Landing Zone** is a pre-configured, secure, scalable, multi-account AWS environment based on best-practice blueprints. It provides the foundational infrastructure that all workloads land on top of.

### Key Analogy

| Concept | Analogy | Purpose |
|---------|---------|---------|
| **AWS Organizations** | The land/plot | Defines the boundary - your accounts exist here |
| **Landing Zone** | Foundation + plumbing + electrical | Pre-built infrastructure (networking, security, logging, identity) |
| **Control Tower** | General contractor | Orchestrates building the landing zone, enforces standards, manages ongoing compliance |

### Why It Matters at Enterprise Scale

- **Governance at speed**: Developers get accounts in minutes, not weeks, with guardrails already in place
- **Separation of duties**: Security, logging, and workloads are isolated by design
- **Compliance by default**: New accounts inherit preventive and detective controls automatically
- **Auditability**: Centralized, immutable logging from day zero
- **Scalability**: Pattern works for 10 accounts or 1,000+ accounts

### Without a Landing Zone

```
Developer: "I need an AWS account"
IT: "Fill out this 47-page form, wait 6 weeks"
Developer: *creates shadow IT account with no logging, no guardrails*
Security: *cries*
```

### With Control Tower

```
Developer: "I need an AWS account"
Platform: *Account Factory provisions in 30 min with full governance*
Security: *sleeps peacefully*
```

---

## 2. What Control Tower Deploys

When you enable Control Tower, it provisions the following:

### Core Components

| Component | What It Does |
|-----------|--------------|
| **Organization** | Creates one if not existing, or uses existing |
| **Security OU** | Organizational Unit containing Log Archive + Audit accounts |
| **Sandbox OU** | Default OU for workload accounts |
| **Log Archive Account** | Centralized, immutable logging destination |
| **Audit Account** | Cross-account read-only security access |
| **IAM Identity Center (SSO)** | Centralized human identity management |
| **CloudTrail Org Trail** | Organization-wide API activity logging |
| **AWS Config** | Enabled in all governed accounts and regions |
| **Guardrails (Controls)** | Preventive + Detective + Proactive policies |
| **Account Factory** | Self-service account provisioning |
| **Dashboard** | Compliance status across all accounts |

### Deployment Sequence (Simplified)

```
1. Create/adopt Organization
2. Create Security OU
3. Create Log Archive Account in Security OU
4. Create Audit Account in Security OU
5. Enable IAM Identity Center
6. Create Organization CloudTrail Trail -> Log Archive S3
7. Enable AWS Config in management account + shared accounts
8. Deploy mandatory guardrails (SCPs + Config Rules)
9. Create Sandbox OU
10. Register Sandbox OU (applies controls)
11. Set up Account Factory (Service Catalog)
12. Populate compliance dashboard
```

---

## 3. Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                              AWS ORGANIZATION                                        │
│                                                                                      │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐ │
│  │                        MANAGEMENT ACCOUNT                                        │ │
│  │                                                                                  │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐    │ │
│  │  │Control Tower │  │Organizations │  │IAM Identity  │  │ CloudTrail       │    │ │
│  │  │  (Console)   │  │  (SCPs)      │  │   Center     │  │ (Org Trail)      │    │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────────┘    │ │
│  │                                                                                  │ │
│  │  ┌──────────────┐  ┌──────────────┐                                             │ │
│  │  │Account       │  │ Service      │                                              │ │
│  │  │  Factory     │  │  Catalog     │                                              │ │
│  │  └──────────────┘  └──────────────┘                                              │ │
│  └─────────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                      │
│  ┌──────────────────────── SECURITY OU ────────────────────────────────────────────┐ │
│  │                                                                                  │ │
│  │  ┌───────────────────────────────┐    ┌───────────────────────────────────────┐ │ │
│  │  │     LOG ARCHIVE ACCOUNT       │    │         AUDIT ACCOUNT                 │ │ │
│  │  │                               │    │                                       │ │ │
│  │  │  • S3: CloudTrail logs (ALL)  │    │  • Cross-account read roles           │ │ │
│  │  │  • S3: Config snapshots (ALL) │    │  • Security Hub (delegated admin)     │ │ │
│  │  │  • S3: VPC Flow Logs          │    │  • GuardDuty (delegated admin)        │ │ │
│  │  │  • S3: ALB/NLB access logs    │    │  • Config Aggregator                  │ │ │
│  │  │  • Lifecycle: Glacier after   │    │  • IAM Access Analyzer (org)          │ │ │
│  │  │    90d, delete after 7 years  │    │  • SNS notifications                  │ │ │
│  │  │  • Object Lock: WORM          │    │  • CloudWatch cross-account           │ │ │
│  │  │  • MFA delete enabled         │    │                                       │ │ │
│  │  └───────────────────────────────┘    └───────────────────────────────────────┘ │ │
│  │                                                                                  │ │
│  └──────────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                      │
│  ┌──────────────────────── WORKLOAD OUs ───────────────────────────────────────────┐ │
│  │                                                                                  │ │
│  │  ┌─── Production OU ────────┐  ┌─── Staging OU ─────────┐  ┌─── Sandbox OU ──┐ │ │
│  │  │                          │  │                         │  │                  │ │ │
│  │  │  ┌──────┐  ┌──────┐     │  │  ┌──────┐  ┌──────┐    │  │  ┌──────┐       │ │ │
│  │  │  │Acct A│  │Acct B│     │  │  │Acct C│  │Acct D│    │  │  │Acct E│       │ │ │
│  │  │  └──────┘  └──────┘     │  │  └──────┘  └──────┘    │  │  └──────┘       │ │ │
│  │  │                          │  │                         │  │                  │ │ │
│  │  │  Strict SCPs             │  │  Moderate SCPs          │  │  Permissive     │ │ │
│  │  │  All detective controls  │  │  Most detective         │  │  Budget limits  │ │ │
│  │  │  Change management       │  │  controls               │  │  Time-limited   │ │ │
│  │  └──────────────────────────┘  └─────────────────────────┘  └────────────────┘ │ │
│  │                                                                                  │ │
│  └──────────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                      │
└─────────────────────────────────────────────────────────────────────────────────────┘

Data Flow:
──────────
  All Accounts ──── CloudTrail Logs ────────► Log Archive S3
  All Accounts ──── Config Snapshots ───────► Log Archive S3
  All Accounts ──── Config Compliance ──────► Audit Account (Aggregator)
  All Accounts ──── GuardDuty Findings ─────► Audit Account (Delegated Admin)
  All Accounts ──── Security Hub Findings ──► Audit Account (Delegated Admin)
  Audit Account ─── Read-Only Access ───────► All Accounts (via assumed roles)
```

---

## 4. Guardrails (Controls)

### Three Implementation Types

| Type | Mechanism | When It Acts | Effect | Example |
|------|-----------|-------------|--------|---------|
| **Preventive** | Service Control Policy (SCP) | Before action executes | Blocks the API call entirely | Deny disabling CloudTrail |
| **Detective** | AWS Config Rule | After resource state changes | Flags non-compliance, triggers remediation | Detect unencrypted S3 bucket |
| **Proactive** | CloudFormation Hook | During CloudFormation deploy | Blocks non-compliant resource creation in CFN | Block CFN creating public S3 bucket |

### Categories

| Category | Behavior | Can Disable? | Examples |
|----------|----------|--------------|----------|
| **Mandatory** | Applied automatically when OU is registered | No | Disallow changes to Log Archive bucket, Disallow CloudTrail config changes, Disallow deletion of IAM roles created by CT |
| **Strongly Recommended** | Opt-in but AWS strongly advises enabling | Yes | Enable encryption for EBS volumes at rest, Disallow internet connection through RDP, Enable MFA for root |
| **Elective** | Opt-in based on organizational requirements | Yes | Disallow access to accounts without MFA, Detect S3 buckets without lifecycle policy |

### Guardrail Identifiers

Controls have identifiers following this pattern:
```
AWS-GR-<CATEGORY>_<DESCRIPTION>

Examples:
  AWS-GR-AUDIT_BUCKET_DELETION_PROHIBITED      (Mandatory, Preventive)
  AWS-GR-ENCRYPTED_VOLUMES                      (Strongly Recommended, Detective)
  AWS-GR-S3_BUCKET_PUBLIC_READ_PROHIBITED       (Elective, Preventive)
```

### Enabling Controls via Console

```
Control Tower Console → Controls → Select Control → Enable on OU
```

### Enabling Controls via Terraform

```hcl
# Enable a control on an OU using the AWS Control Tower Controls API
resource "aws_controltower_control" "deny_public_s3" {
  control_identifier = "arn:aws:controltower:us-east-1::control/AWS-GR_S3_BUCKET_PUBLIC_READ_PROHIBITED"
  target_identifier  = "arn:aws:organizations::111111111111:ou/o-abc123/ou-defg-hijklmno"
}

resource "aws_controltower_control" "require_ebs_encryption" {
  control_identifier = "arn:aws:controltower:us-east-1::control/AWS-GR_ENCRYPTED_VOLUMES"
  target_identifier  = "arn:aws:organizations::111111111111:ou/o-abc123/ou-defg-hijklmno"
}

# Enable multiple controls on production OU
locals {
  production_ou_arn = "arn:aws:organizations::111111111111:ou/o-abc123/ou-prod-12345"
  
  production_controls = [
    "AWS-GR_ENCRYPTED_VOLUMES",
    "AWS-GR_S3_BUCKET_PUBLIC_READ_PROHIBITED",
    "AWS-GR_S3_BUCKET_PUBLIC_WRITE_PROHIBITED",
    "AWS-GR_RESTRICT_ROOT_USER_ACCESS_KEYS",
    "AWS-GR_ROOT_ACCOUNT_MFA_ENABLED",
    "AWS-GR_RDS_INSTANCE_PUBLIC_ACCESS_CHECK",
  ]
}

resource "aws_controltower_control" "production_controls" {
  for_each = toset(local.production_controls)

  control_identifier = "arn:aws:controltower:us-east-1::control/${each.value}"
  target_identifier  = local.production_ou_arn
}
```

### Enabling Controls via AWS CLI

```bash
# Enable a control
aws controltower enable-control \
  --control-identifier "arn:aws:controltower:us-east-1::control/AWS-GR_ENCRYPTED_VOLUMES" \
  --target-identifier "arn:aws:organizations::111111111111:ou/o-abc123/ou-prod-12345"

# List enabled controls for an OU
aws controltower list-enabled-controls \
  --target-identifier "arn:aws:organizations::111111111111:ou/o-abc123/ou-prod-12345"
```

### Proactive Controls - CloudFormation Hooks

```json
// Example: Proactive control blocks non-encrypted RDS in CloudFormation
// This happens BEFORE the resource is created
{
  "HookType": "AWS::RDS::DBInstance",
  "TargetType": "RESOURCE",
  "Action": "CREATE",
  "Status": "FAILED",
  "Message": "Proactive control CT.RDS.PR.1 violated: RDS instance must have StorageEncrypted set to true"
}
```

### Guardrail Strategy for Enterprise

```
┌─────────────────────────────────────────────────────┐
│              GUARDRAIL STRATEGY                       │
├─────────────────────────────────────────────────────┤
│                                                      │
│  Root (Organization level)                           │
│  └── Mandatory controls (always on)                  │
│      • Deny CloudTrail changes                       │
│      • Deny Log Archive bucket deletion              │
│                                                      │
│  Security OU                                         │
│  └── All strongly recommended + additional elective  │
│                                                      │
│  Production OU                                       │
│  └── All strongly recommended                        │
│  └── Deny public S3/RDS/EC2                          │
│  └── Require encryption everywhere                   │
│  └── Restrict regions                                │
│  └── Proactive controls for IaC deployments          │
│                                                      │
│  Staging OU                                          │
│  └── Most strongly recommended                       │
│  └── Detective only (alert, don't block)             │
│                                                      │
│  Sandbox OU                                          │
│  └── Minimal preventive (cost controls, region)      │
│  └── Time-based auto-nuke (custom)                   │
│                                                      │
└─────────────────────────────────────────────────────┘
```

---

## 5. Log Archive Account Deep Dive

### What Goes There

| Log Source | Service | Purpose |
|-----------|---------|---------|
| CloudTrail logs | ALL accounts (org trail) | API audit trail |
| Config snapshots | ALL accounts | Resource configuration history |
| Config compliance | ALL accounts | Compliance evaluation results |
| VPC Flow Logs | Workload accounts | Network traffic analysis |
| ALB/NLB Access Logs | Workload accounts | Load balancer request logging |
| S3 Access Logs | Critical buckets | Data access auditing |
| CloudFront Logs | Edge distributions | CDN request logging |
| WAF Logs | Global/Regional | Security event logging |
| DNS Query Logs | Route 53 Resolver | DNS query auditing |

### Bucket Policy - Deny Delete (Critical)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudTrailWrite",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudtrail.amazonaws.com"
      },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::aws-controltower-logs-111111111111-us-east-1/o-abc123/AWSLogs/*",
      "Condition": {
        "StringEquals": {
          "s3:x-amz-acl": "bucket-owner-full-control",
          "aws:SourceOrgID": "o-abc123"
        }
      }
    },
    {
      "Sid": "AllowConfigWrite",
      "Effect": "Allow",
      "Principal": {
        "Service": "config.amazonaws.com"
      },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::aws-controltower-logs-111111111111-us-east-1/o-abc123/AWSLogs/*/Config/*",
      "Condition": {
        "StringEquals": {
          "aws:SourceOrgID": "o-abc123"
        }
      }
    },
    {
      "Sid": "DenyDeletionByAnyone",
      "Effect": "Deny",
      "Principal": "*",
      "Action": [
        "s3:DeleteObject",
        "s3:DeleteObjectVersion",
        "s3:PutLifecycleConfiguration"
      ],
      "Resource": "arn:aws:s3:::aws-controltower-logs-111111111111-us-east-1/*"
    },
    {
      "Sid": "DenyBucketDeletion",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:DeleteBucket",
      "Resource": "arn:aws:s3:::aws-controltower-logs-111111111111-us-east-1"
    },
    {
      "Sid": "DenyUnencryptedPut",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::aws-controltower-logs-111111111111-us-east-1/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-server-side-encryption": "aws:kms"
        }
      }
    }
  ]
}
```

### Why It Must Be Separate

```
Threat Scenario: Attacker compromises workload account root credentials

WITHOUT separate Log Archive:
  Attacker → root access → delete CloudTrail logs → cover tracks → undetected

WITH separate Log Archive (CT design):
  Attacker → root access in workload account
  Attacker → CANNOT access Log Archive account (different account, different credentials)
  Attacker → CANNOT delete logs (SCP denies, bucket policy denies)
  Security team → sees ALL attacker activity in Log Archive → responds
```

### Enterprise Enhancements to Log Archive

```
┌─────────────────────────────────────────────────────────┐
│              LOG ARCHIVE BEST PRACTICES                   │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  1. S3 Object Lock (WORM - Write Once Read Many)         │
│     └── Governance mode: admin can override              │
│     └── Compliance mode: NO ONE can delete (not even     │
│         AWS support) until retention expires              │
│                                                          │
│  2. MFA Delete enabled on bucket versioning              │
│     └── Requires MFA + root credentials to delete        │
│                                                          │
│  3. Cross-Region Replication                             │
│     └── Replicate to another region for DR               │
│                                                          │
│  4. S3 Lifecycle Rules (set by platform team)            │
│     └── Standard: 0-90 days                              │
│     └── Glacier Instant Retrieval: 90-365 days           │
│     └── Glacier Deep Archive: 365 days - 7 years         │
│     └── Expire: after 7 years (compliance dependent)     │
│                                                          │
│  5. KMS Encryption with org-level key                    │
│     └── Key policy restricts decrypt to security team    │
│                                                          │
│  6. Access Logging on the log bucket itself              │
│     └── "Who accessed our audit logs?"                   │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

---

## 6. Audit Account Deep Dive

### Purpose

The Audit Account is the **security operations center** of your landing zone. It provides:
- Cross-account read access to ALL member accounts
- Delegated administration for security services
- Centralized security findings aggregation
- A clean-room for security investigation

### IAM Roles in Every Member Account

Control Tower creates these roles in every governed account:

| Role | Access Level | Who Assumes It | Purpose |
|------|-------------|----------------|---------|
| `AWSControlTowerExecution` | AdministratorAccess | Management account only | CT management operations |
| `aws-controltower-AuditReadOnlyRole` | ReadOnly | Audit account | Security team read access |
| `aws-controltower-AuditAdministratorRole` | AdministratorAccess | Audit account (break-glass) | Incident response |

### Trust Policy Example (ReadOnly Role in Member Account)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::222222222222:root"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "aws:PrincipalOrgID": "o-abc123"
        }
      }
    }
  ]
}
```
*(222222222222 = Audit Account ID)*

### Delegated Admin Services

The Audit Account should be designated as delegated administrator for:

| Service | What It Provides | Setup |
|---------|------------------|-------|
| **Security Hub** | Aggregated security findings across all accounts | `aws securityhub enable-organization-admin-account` |
| **GuardDuty** | Threat detection findings from all accounts | `aws guardduty enable-organization-admin-account` |
| **IAM Access Analyzer** | External access findings for all accounts | `aws accessanalyzer enable` (org-level) |
| **AWS Config Aggregator** | Compliance view across all accounts | Aggregator with org authorization |
| **Detective** | Investigation graphs from all accounts | `aws detective enable-organization-admin-account` |
| **Macie** | Sensitive data findings | `aws macie2 enable-organization-admin-account` |
| **Inspector** | Vulnerability findings | `aws inspector2 enable-delegated-admin-account` |
| **Firewall Manager** | Centralized firewall policies | `aws fms associate-admin-account` |

### How Security Team Uses It

```
┌────────────────────────────────────────────────────────────────┐
│                SECURITY TEAM WORKFLOWS                          │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Daily Operations (via Audit Account):                          │
│  ├── Review Security Hub dashboard (critical/high findings)     │
│  ├── Triage GuardDuty alerts                                    │
│  ├── Check Config compliance drift                              │
│  └── Review IAM Access Analyzer external access                 │
│                                                                 │
│  Investigation (assume ReadOnly role into member):              │
│  ├── Examine CloudWatch Logs in suspect account                 │
│  ├── Review IAM policy changes                                  │
│  ├── Check resource configurations                              │
│  └── Correlate with CloudTrail (in Log Archive)                 │
│                                                                 │
│  Incident Response (assume Admin role - break glass):           │
│  ├── Isolate compromised resources (modify SGs/NACLs)           │
│  ├── Revoke IAM sessions                                        │
│  ├── Disable access keys                                        │
│  └── Document actions in incident ticket                        │
│                                                                 │
│  Automation (Lambda in Audit Account):                          │
│  ├── Auto-remediate non-compliant resources                     │
│  ├── Auto-quarantine compromised instances                      │
│  ├── Notify on critical findings (Slack/PagerDuty)              │
│  └── Generate compliance reports                                │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### Example: Cross-Account Assume Role Script

```python
import boto3

def get_member_account_session(member_account_id, role="aws-controltower-AuditReadOnlyRole"):
    """Assume read-only role into any member account from Audit Account."""
    sts = boto3.client('sts')
    
    response = sts.assume_role(
        RoleArn=f"arn:aws:iam::{member_account_id}:role/{role}",
        RoleSessionName="security-investigation",
        DurationSeconds=3600
    )
    
    return boto3.Session(
        aws_access_key_id=response['Credentials']['AccessKeyId'],
        aws_secret_access_key=response['Credentials']['SecretAccessKey'],
        aws_session_token=response['Credentials']['SessionToken']
    )

# Investigate a member account
session = get_member_account_session("333333333333")
ec2 = session.client('ec2', region_name='us-east-1')
instances = ec2.describe_instances()
```

---

## 7. Landing Zone Customization

### Three Layers of Customization

```
┌────────────────────────────────────────────────────────────────┐
│  LAYER 3: Application-Specific                                  │
│  ─────────────────────────────                                  │
│  App teams deploy: services, databases, application IAM         │
│  Deployed by: App team pipelines (CDK/Terraform)                │
├────────────────────────────────────────────────────────────────┤
│  LAYER 2: Platform Customizations                               │
│  ────────────────────────────────                               │
│  Platform team deploys: VPC, TGW, DNS, extra IAM baseline,      │
│  extra Config rules, security agents, backup policies           │
│  Deployed by: CfCT or AFT customizations                        │
├────────────────────────────────────────────────────────────────┤
│  LAYER 1: Control Tower Base                                    │
│  ────────────────────────────                                   │
│  AWS deploys: Org structure, SCPs, Config, CloudTrail,          │
│  IAM Identity Center, Log Archive, Audit Account                │
│  Deployed by: Control Tower (managed by AWS)                    │
└────────────────────────────────────────────────────────────────┘
```

### Layer 2 Options: CfCT vs AFT

#### CfCT (Customizations for Control Tower)

- Uses CloudFormation StackSets triggered by Control Tower lifecycle events
- Deploys additional resources into accounts when they are created or updated
- Git-based (CodeCommit or external repo)

#### AFT (Account Factory for Terraform)

- Replaces the Service Catalog Account Factory with a Terraform-based pipeline
- Full account provisioning AND customization via Terraform
- CodePipeline + Step Functions + Lambda + DynamoDB

### Comparison Table

| Dimension | CfCT | AFT |
|-----------|------|-----|
| **Language** | CloudFormation / StackSets | Terraform (HCL) |
| **Trigger** | CT Lifecycle Events (EventBridge) | Git push to account-request repo |
| **Account Creation** | Still uses Service Catalog Account Factory | Replaces Account Factory entirely |
| **Customization Scope** | Post-account-creation StackSets | Full account lifecycle (creation + customization) |
| **Pipeline** | CodePipeline + Lambda | CodePipeline + Step Functions + Lambda |
| **State Management** | CloudFormation stacks | Terraform state (S3 backend) |
| **Multi-Region** | StackSet regions parameter | Terraform provider aliases |
| **Complexity** | Medium | High (but more powerful) |
| **Best For** | CloudFormation-native shops, simpler customizations | Terraform-native shops, complex account baselines |
| **Repo Structure** | Single repo with manifest.yaml | 4 repos (account-request, global, account, provisioning) |
| **Account Metadata** | Limited | Rich (DynamoDB, tags, custom fields) |
| **Drift Handling** | StackSet drift detection | Terraform plan/apply on schedule |
| **Testing** | cfn-lint, taskcat | terraform validate, plan, sentinel/OPA |

### CfCT Manifest Example

```yaml
# manifest.yaml
---
region: us-east-1
version: 2021-03-15

resources:
  - name: baseline-vpc
    resource_file: templates/vpc-baseline.yaml
    parameters:
      - parameter_key: VPCCidr
        parameter_value: "10.0.0.0/16"
      - parameter_key: Environment
        parameter_value: production
    deployment_targets:
      organizational_units:
        - Production
        - Staging
    regions:
      - us-east-1
      - eu-west-1

  - name: security-baseline
    resource_file: templates/security-baseline.yaml
    deployment_targets:
      organizational_units:
        - Production
        - Staging
        - Sandbox
    regions:
      - us-east-1
      - eu-west-1
      - ap-southeast-1

  - name: transit-gateway-attachment
    resource_file: templates/tgw-attachment.yaml
    parameters:
      - parameter_key: TransitGatewayId
        parameter_value: $[alfred_ssm_/org/network/tgw-id]
    deployment_targets:
      organizational_units:
        - Production
        - Staging
    regions:
      - us-east-1

  - name: dns-resolution
    resource_file: templates/route53-resolver.yaml
    deployment_targets:
      organizational_units:
        - Production
    regions:
      - us-east-1
      - eu-west-1
```

### Common Layer 2 Customizations

| Customization | What It Does | Why |
|--------------|--------------|-----|
| VPC Baseline | Standard VPC with private subnets, NAT, TGW attachment | Consistent networking |
| Transit Gateway Attachment | Connect account VPC to shared TGW | Hub-and-spoke networking |
| DNS Resolution | Route 53 Resolver rules, PHZ associations | Centralized DNS |
| IAM Baseline | Permission boundaries, additional SCPs, break-glass role | Defense in depth |
| Security Agents | CloudWatch agent, SSM agent config, EDR agent | Observability + security |
| AWS Config Extra Rules | Organization-specific compliance rules | Regulatory requirements |
| Backup Policies | AWS Backup vault + plan for all tagged resources | Data protection |
| Budget Alerts | AWS Budgets with SNS notification | Cost governance |

---

## 8. Account Factory Deep Dive

### Option A: Service Catalog Account Factory (Built-in)

**What it is**: A Service Catalog product that provisions new accounts with CT governance.

**What happens when you launch it**:
1. Creates new AWS account via Organizations API
2. Moves account to specified OU
3. Applies all guardrails for that OU
4. Enables AWS Config + CloudTrail
5. Creates IAM Identity Center user/group assignment
6. Sends CloudTrail logs to Log Archive
7. Creates AWSControlTowerExecution role

**Inputs required**:
- Account name
- Account email (unique)
- IAM Identity Center user email
- OU placement
- (Optional) VPC configuration

**Limitations**:
- GUI-driven (not GitOps-native)
- Limited customization at creation time
- No Terraform/IaC state management
- No built-in pipeline for account baselines
- Manual process does not scale beyond ~50 accounts

### Option B: Account Factory for Terraform (AFT)

**What it is**: A Terraform-native replacement for Account Factory that provides full GitOps account lifecycle management.

### AFT Architecture

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                        AFT MANAGEMENT ACCOUNT                                 │
│                                                                               │
│  ┌──────────────┐    ┌──────────────────┐    ┌────────────────────────────┐  │
│  │  CodeCommit  │───▶│  CodePipeline    │───▶│  Step Functions            │  │
│  │  (4 repos)   │    │  (CI/CD)         │    │  (Orchestration)           │  │
│  └──────────────┘    └──────────────────┘    └────────────┬───────────────┘  │
│                                                            │                  │
│  ┌──────────────┐    ┌──────────────────┐                 │                  │
│  │  DynamoDB    │    │  Lambda          │◀────────────────┘                  │
│  │  (Metadata)  │    │  (Account create │                                    │
│  │              │    │   + customize)   │                                    │
│  └──────────────┘    └──────────────────┘                                    │
│                                                                               │
│  ┌──────────────┐    ┌──────────────────┐                                    │
│  │  S3          │    │  SNS             │                                    │
│  │  (TF State)  │    │  (Notifications) │                                    │
│  └──────────────┘    └──────────────────┘                                    │
│                                                                               │
└──────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
                     Control Tower Account Factory API
                                    │
                                    ▼
                          New Account Created
                                    │
                                    ▼
                    ┌───────────────────────────────┐
                    │  Customization Pipeline Runs   │
                    │  (global → account-specific)   │
                    └───────────────────────────────┘
```

### The 4 AFT Repositories

| Repo | Purpose | Content | When It Runs |
|------|---------|---------|-------------|
| **aft-account-request** | Define accounts to create | Terraform files with account specs (name, email, OU, SSO, tags) | On push: creates/updates accounts |
| **aft-global-customizations** | Baseline applied to ALL accounts | Terraform code (VPC, IAM, security agents, Config rules) | After every account creation/update |
| **aft-account-customizations** | Per-account or per-OU customizations | Terraform code in folders matching account/OU name | After global customizations complete |
| **aft-account-provisioning-customizations** | Pre-customization hooks | Terraform/Python for steps that must run before account baseline | Before global customizations |

### AFT Account Request Example

```hcl
# aft-account-request/terraform/workload-account-alpha.tf

module "workload_alpha" {
  source = "./modules/aft-account-request"

  control_tower_parameters = {
    AccountEmail              = "aws+workload-alpha@company.internal"
    AccountName               = "workload-alpha"
    ManagedOrganizationalUnit = "Production"
    SSOUserEmail              = "platform-team@company.internal"
    SSOUserFirstName          = "Platform"
    SSOUserLastName           = "Team"
  }

  account_tags = {
    environment   = "production"
    cost-center   = "CC-1234"
    business-unit = "payments"
    data-classification = "confidential"
    owner         = "payments-team"
  }

  account_customizations_name = "production-workload"  # maps to folder in account-customizations

  change_management_parameters = {
    change_requested_by = "platform-team"
    change_reason       = "New payments microservice account"
  }
}
```

### AFT Global Customizations Example

```hcl
# aft-global-customizations/terraform/main.tf
# Applied to EVERY account

# VPC Baseline
module "vpc" {
  source = "./modules/vpc"
  
  cidr_block = var.vpc_cidr  # pulled from account metadata
  azs        = ["us-east-1a", "us-east-1b", "us-east-1c"]
  
  enable_nat_gateway = true
  single_nat_gateway = var.environment == "sandbox" ? true : false
  
  tags = local.common_tags
}

# IAM Baseline
module "iam_baseline" {
  source = "./modules/iam-baseline"
  
  permission_boundary_arn = aws_iam_policy.permission_boundary.arn
  enable_break_glass_role = true
}

# Security Baseline
module "security_baseline" {
  source = "./modules/security-baseline"
  
  enable_guardduty     = true
  enable_securityhub   = true
  enable_access_analyzer = true
  
  security_account_id = var.audit_account_id
}

# Backup Baseline
module "backup" {
  source = "./modules/backup-baseline"
  
  backup_vault_name = "organization-vault"
  retention_days    = 35
}
```

### When to Use Which

| Scenario | Recommendation |
|----------|---------------|
| < 30 accounts, simple needs, CloudFormation shop | Service Catalog Account Factory + CfCT |
| > 30 accounts, Terraform-native, GitOps culture | AFT |
| Need rich account metadata/tagging | AFT (DynamoDB metadata) |
| Need per-account customizations | AFT (account-customizations repo) |
| Quick proof-of-concept | Service Catalog Account Factory |
| Full enterprise platform | AFT |
| Mixed IaC (some CFN, some TF) | AFT for accounts + CfCT for CFN-specific baselines |

---

## 9. Control Tower Lifecycle Events

### What They Are

Control Tower emits EventBridge events for every significant operation. These enable event-driven automation without polling.

### Key Lifecycle Events

| Event | When It Fires | Common Automation |
|-------|--------------|-------------------|
| `CreateManagedAccount` | New account created via Account Factory | CMDB update, Jira ticket, Slack notification |
| `UpdateManagedAccount` | Account moved to different OU | Update network config, adjust guardrails |
| `EnableGuardrail` | Guardrail enabled on an OU | Compliance dashboard update |
| `DisableGuardrail` | Guardrail disabled | Alert security team |
| `SetupLandingZone` | Landing zone initial setup complete | Post-setup automation |
| `UpdateLandingZone` | Landing zone version updated | Verify customizations still work |
| `RegisterOrganizationalUnit` | New OU registered with CT | Apply OU-specific baseline |
| `DeregisterOrganizationalUnit` | OU removed from CT governance | Cleanup automation |

### Event Structure Example

```json
{
  "version": "0",
  "id": "abcdefgh-1234-5678-abcd-123456789012",
  "detail-type": "AWS Service Event via CloudTrail",
  "source": "aws.controltower",
  "account": "111111111111",
  "time": "2024-01-15T10:30:00Z",
  "region": "us-east-1",
  "detail": {
    "eventName": "CreateManagedAccount",
    "eventSource": "controltower.amazonaws.com",
    "serviceEventDetails": {
      "createManagedAccountStatus": {
        "organizationalUnit": {
          "organizationalUnitName": "Production",
          "organizationalUnitId": "ou-abc1-23456789"
        },
        "account": {
          "accountName": "workload-alpha",
          "accountId": "333333333333"
        },
        "state": "SUCCEEDED",
        "message": "AWS Control Tower successfully created a managed account."
      }
    }
  }
}
```

### Common Automations

```python
# Lambda function triggered by CreateManagedAccount event

import json
import boto3
import requests

def handler(event, context):
    detail = event['detail']['serviceEventDetails']['createManagedAccountStatus']
    
    account_id = detail['account']['accountId']
    account_name = detail['account']['accountName']
    ou_name = detail['organizationalUnit']['organizationalUnitName']
    state = detail['state']
    
    if state != 'SUCCEEDED':
        notify_failure(account_name, state)
        return
    
    # 1. Update CMDB
    update_cmdb(account_id, account_name, ou_name)
    
    # 2. Create Jira ticket for account owner
    create_jira_ticket(account_name, account_id, ou_name)
    
    # 3. Register DNS delegation
    setup_dns_delegation(account_id, account_name)
    
    # 4. Notify Slack
    notify_slack(account_name, account_id, ou_name)
    
    # 5. Add to IP address management (IPAM)
    allocate_cidr_from_ipam(account_id, ou_name)
    
    # 6. Create Transit Gateway attachment request
    request_tgw_attachment(account_id)


def update_cmdb(account_id, name, ou):
    """Register account in ServiceNow CMDB."""
    dynamodb = boto3.resource('dynamodb')
    table = dynamodb.Table('account-registry')
    table.put_item(Item={
        'account_id': account_id,
        'account_name': name,
        'ou': ou,
        'status': 'active',
        'created_at': str(context.get_remaining_time_in_millis())
    })


def notify_slack(name, account_id, ou):
    """Send Slack notification to platform channel."""
    webhook_url = get_secret('slack-webhook-url')  # from Secrets Manager
    message = {
        "blocks": [
            {
                "type": "section",
                "text": {
                    "type": "mrkdwn",
                    "text": f":white_check_mark: *New Account Created*\n"
                            f"*Name:* {name}\n"
                            f"*ID:* {account_id}\n"
                            f"*OU:* {ou}"
                }
            }
        ]
    }
    requests.post(webhook_url, json=message)
```

### EventBridge Rule (Terraform)

```hcl
resource "aws_cloudwatch_event_rule" "account_created" {
  name        = "control-tower-account-created"
  description = "Fires when Control Tower creates a new managed account"

  event_pattern = jsonencode({
    source      = ["aws.controltower"]
    detail-type = ["AWS Service Event via CloudTrail"]
    detail = {
      eventName = ["CreateManagedAccount"]
      serviceEventDetails = {
        createManagedAccountStatus = {
          state = ["SUCCEEDED"]
        }
      }
    }
  })
}

resource "aws_cloudwatch_event_target" "account_created_lambda" {
  rule      = aws_cloudwatch_event_rule.account_created.name
  target_id = "account-onboarding-automation"
  arn       = aws_lambda_function.account_onboarding.arn
}

resource "aws_lambda_permission" "allow_eventbridge" {
  statement_id  = "AllowEventBridgeInvoke"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.account_onboarding.function_name
  principal     = "events.amazonaws.com"
  source_arn    = aws_cloudwatch_event_rule.account_created.arn
}
```

---

## 10. Landing Zone Updates & Drift

### Landing Zone Versions

Control Tower releases new Landing Zone versions with:
- New guardrails
- New AWS service integrations
- Bug fixes and security improvements
- Region availability updates

```
Update Process:
1. AWS releases new LZ version (e.g., 3.3)
2. CT console shows "Update available" banner
3. Admin reviews release notes
4. Admin triggers update (can take 30-60 min)
5. CT updates internal resources (StackSets, SCPs, Config rules)
6. All governed accounts are updated
7. Verify customizations still function correctly
```

### Drift Detection

**What causes drift:**

| Drift Type | Cause | Example |
|-----------|-------|---------|
| **SCP Drift** | Someone modifies/deletes an SCP managed by CT | Removing the deny-cloudtrail-changes SCP |
| **OU Drift** | Account moved out of registered OU | Moving account directly via Organizations console |
| **Account Drift** | Managed account removed from org | Closing or removing account directly |
| **CloudTrail Drift** | Org trail configuration changed | Disabling org trail, changing log destination |
| **Config Drift** | AWS Config recorder/delivery channel modified | Disabling Config in a governed account |
| **IAM Drift** | CT-managed roles modified/deleted | Deleting AWSControlTowerExecution role |

**What happens when drift is detected:**

```
┌──────────────────────────────────────────────────────────────┐
│                    DRIFT DETECTED                              │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│  1. CT Dashboard shows "In drift" status (yellow/red)         │
│  2. SNS notification sent to CT admin                         │
│  3. Affected OU shows "Registration" issue                    │
│  4. Some CT operations may be blocked until drift resolved    │
│  5. New account creation in affected OU may fail              │
│                                                               │
│  Resolution:                                                  │
│  ├── Manual: Revert the change that caused drift              │
│  ├── Re-register OU: CT re-applies baseline                   │
│  ├── Update Landing Zone: Forces re-baseline everything       │
│  └── Account re-enrollment: For individual account drift      │
│                                                               │
└──────────────────────────────────────────────────────────────┘
```

### Preventing Drift

```hcl
# SCP to prevent modification of Control Tower resources
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ProtectCTRoles",
      "Effect": "Deny",
      "Action": [
        "iam:DeleteRole",
        "iam:UpdateRole",
        "iam:DeleteRolePolicy",
        "iam:PutRolePolicy",
        "iam:AttachRolePolicy",
        "iam:DetachRolePolicy"
      ],
      "Resource": [
        "arn:aws:iam::*:role/AWSControlTower*",
        "arn:aws:iam::*:role/aws-controltower-*"
      ],
      "Condition": {
        "StringNotLike": {
          "aws:PrincipalArn": [
            "arn:aws:iam::*:role/AWSControlTowerExecution",
            "arn:aws:iam::*:role/stacksets-exec-*"
          ]
        }
      }
    },
    {
      "Sid": "ProtectCTCloudTrail",
      "Effect": "Deny",
      "Action": [
        "cloudtrail:DeleteTrail",
        "cloudtrail:StopLogging",
        "cloudtrail:UpdateTrail",
        "cloudtrail:PutEventSelectors"
      ],
      "Resource": "arn:aws:cloudtrail:*:*:trail/aws-controltower-*",
      "Condition": {
        "StringNotLike": {
          "aws:PrincipalArn": "arn:aws:iam::*:role/AWSControlTowerExecution"
        }
      }
    }
  ]
}
```

### Handling Landing Zone Updates with Customizations

```
Pre-Update Checklist:
├── 1. Review CT release notes for breaking changes
├── 2. Check if new guardrails conflict with existing customizations
├── 3. Test update in non-production landing zone (if available)
├── 4. Notify platform team and security team
├── 5. Schedule maintenance window
├── 6. Trigger update
├── 7. Verify all StackSets completed successfully
├── 8. Run CfCT/AFT pipeline to re-apply customizations
├── 9. Verify compliance dashboard shows no regressions
└── 10. Confirm account provisioning still works (test account)
```

---

## 11. Architecture Decisions

| Decision | Options | Recommendation | Rationale |
|----------|---------|----------------|-----------|
| **CT vs Custom Landing Zone** | Control Tower / Custom-built (CloudFormation/Terraform) | Control Tower unless you have extreme customization needs | CT is maintained by AWS, handles upgrades, covers 90% of use cases. Custom LZ = significant undifferentiated heavy lifting |
| **Region Strategy** | CT home region + governed regions / All regions | Enable CT in regions you operate + regions you MUST deny | CT must be enabled per-region. Start with 2-3, expand. Use SCPs to deny unapproved regions |
| **Enrolling Existing Accounts** | Fresh start / Enroll existing | Enroll existing accounts into CT | Use `Enroll Account` feature. Requires: Config enabled, no conflicting SCPs. May need cleanup first |
| **Guardrail Strategy** | Conservative (all controls on all OUs) / Tiered | Tiered by OU risk profile | Production gets everything, Sandbox gets minimal. Prevents developer friction without sacrificing prod security |
| **Account Factory Choice** | Service Catalog / AFT / Custom pipeline | AFT for enterprise scale | GitOps-native, supports metadata, per-account customization, and scales to 1000+ accounts |
| **Customization Tool** | CfCT / AFT customizations / Both | AFT if Terraform shop; CfCT if CloudFormation shop; Both is valid | Avoid mixing unnecessarily. Pick one primary tool |
| **OU Structure Depth** | Flat (few OUs) / Deep (nested OUs) | 2-3 levels max | CT supports nested OUs. Use: Root → Environment → Business Unit. Deeper = more SCP inheritance complexity |
| **Identity Model** | IAM Identity Center / External IdP federated to IAM IC | External IdP (Okta/Azure AD) federated to IAM Identity Center | SSO via SAML/SCIM. Single source of truth for identities. Automated provisioning/deprovisioning |
| **Number of Accounts** | Few shared accounts / Many single-purpose accounts | One account per workload per environment | Blast radius isolation. An account is a hard security boundary |
| **CT Home Region** | Any supported region | Same as your primary operating region | Simplifies management. CT management resources live here |

### Enrolling Existing Accounts - Process

```
Pre-enrollment checklist:
1. Account must be in the Organization already
2. Account must NOT have Config recorder in conflicting state
3. Remove any conflicting SCPs
4. Ensure no VPC in default region conflicts with CT networking

Enrollment Steps:
1. CT Console → Organization → Select account → Enroll
2. CT creates required roles (AWSControlTowerExecution)
3. CT enables Config recorder + delivery channel
4. CT applies all OU-level guardrails
5. CT starts sending logs to Log Archive
6. Account appears in CT dashboard as "Enrolled"

Post-enrollment:
- Verify compliance status
- Run CfCT/AFT customization pipeline for the account
- Validate existing workloads still function (SCPs may block)
```

---

## 12. Interview-Ready Talking Points

### 1. The Value Proposition
> "Control Tower gives us a managed landing zone that handles the undifferentiated heavy lifting of multi-account governance - org structure, centralized logging, detective and preventive controls, and identity management - so our platform team can focus on the customizations that differentiate our environment, like network topology and application-specific baselines."

### 2. Defense in Depth via Account Separation
> "We implement defense in depth through strict account separation: Log Archive is immutable and inaccessible even to workload account root users, the Audit Account provides cross-account visibility without the ability to modify, and workload accounts are isolated blast-radius containers. An attacker who compromises one account cannot tamper with the audit trail or pivot laterally without triggering GuardDuty alerts."

### 3. Guardrail Philosophy
> "Our guardrail strategy is tiered by risk: production OUs get maximum preventive controls - blocking public S3, unencrypted storage, and unapproved regions at the API level. Staging gets the same detective controls but fewer preventive ones so teams can experiment safely. Sandbox accounts get cost guardrails and region restrictions only, with auto-cleanup after 7 days. This balances governance with developer velocity."

### 4. Scale Through Automation
> "We use Account Factory for Terraform with four repositories: account-request for declarative account definitions, global-customizations for our universal baseline, account-customizations for per-OU specifics like network topology, and provisioning-customizations for pre-baseline hooks. A new account goes from request to fully-baselined in under 45 minutes with zero manual intervention - the developer merges a PR and everything flows through."

### 5. Operational Excellence
> "Landing Zone operations is a continuous discipline, not a one-time setup. We monitor for drift via CT's built-in detection, run weekly compliance reports from the Audit Account's Config Aggregator, test landing zone updates in our non-production organization first, and treat our customization repositories with the same rigor as production application code - peer review, automated testing, and staged rollout."

---

## 13. References

| Resource | URL |
|----------|-----|
| Control Tower User Guide | https://docs.aws.amazon.com/controltower/latest/userguide/ |
| Controls Reference Guide | https://docs.aws.amazon.com/controltower/latest/controlreference/ |
| Landing Zone Best Practices (Well-Architected) | https://docs.aws.amazon.com/wellarchitected/latest/organizational-excellence-pillar/ |
| Customizations for Control Tower (CfCT) | https://docs.aws.amazon.com/solutions/latest/customizations-for-aws-control-tower/ |
| Account Factory for Terraform (AFT) | https://docs.aws.amazon.com/controltower/latest/userguide/aft-overview.html |
| Control Tower Lifecycle Events | https://docs.aws.amazon.com/controltower/latest/userguide/lifecycle-events.html |
| AWS Security Reference Architecture | https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/ |
| Control Tower API Reference | https://docs.aws.amazon.com/controltower/latest/APIReference/ |
| Terraform AWS Control Tower Provider | https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/controltower_control |
| AWS Organizations Best Practices | https://docs.aws.amazon.com/organizations/latest/userguide/orgs_best-practices.html |

---

## Quick Reference Card

```
┌────────────────────────────────────────────────────────────────────┐
│              CONTROL TOWER QUICK REFERENCE                          │
├────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Core Accounts:                                                     │
│    Management  = CT console + Organizations + IAM Identity Center   │
│    Log Archive = Immutable centralized logs (CloudTrail + Config)   │
│    Audit       = Security operations (delegated admin services)     │
│                                                                     │
│  Controls:                                                          │
│    Preventive  = SCP (blocks before)                                │
│    Detective   = Config Rule (alerts after)                         │
│    Proactive   = CFN Hook (blocks during deploy)                    │
│                                                                     │
│  Customization:                                                     │
│    CfCT = CloudFormation StackSets + manifest.yaml                  │
│    AFT  = Terraform + 4 repos + CodePipeline + Step Functions       │
│                                                                     │
│  Events:                                                            │
│    Source: aws.controltower → EventBridge → Lambda/SNS/SQS          │
│                                                                     │
│  Key Limits:                                                        │
│    Max SCPs per account: 5                                          │
│    Max SCP size: 5,120 characters                                   │
│    Max Config rules per account: 400                                │
│    Max accounts per org: soft limit, request increase               │
│    CT governed regions: must be explicitly enabled                   │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```
