# AWS Control Tower & Landing Zones - Scenario-Based Interview Questions

---

## Scenario 1: Acquisition Integration

### Question

> Your company just acquired a startup that has 25 standalone AWS accounts with no AWS Organization, no MFA on root accounts, no centralized logging, and inconsistent tagging. Three of those accounts process HIPAA-regulated health data. You need to integrate all 25 accounts into your existing Control Tower landing zone within 90 days with zero downtime to production workloads. Walk me through your approach.

### Answer

**Phase 0: Immediate Risk Mitigation (Days 1-7)**

Before any organizational integration, address critical security gaps:

```bash
# For each of the 25 accounts - enable MFA on root (manual process)
# Script to audit current state across all accounts using assumed roles

#!/bin/bash
for ACCOUNT_ID in $(cat acquired_accounts.txt); do
  # Assume role in target account (requires cross-account trust)
  CREDS=$(aws sts assume-role \
    --role-arn "arn:aws:iam::${ACCOUNT_ID}:role/AcquisitionAuditRole" \
    --role-session-name "security-audit")

  # Check MFA status
  aws iam get-account-summary --query 'SummaryMap.AccountMFAEnabled'
  
  # Check CloudTrail status
  aws cloudtrail get-trail-status --name default --region us-east-1
  
  # Check for public S3 buckets
  aws s3api list-buckets | jq -r '.Buckets[].Name' | while read bucket; do
    aws s3api get-public-access-block --bucket "$bucket" 2>/dev/null || \
      echo "ALERT: No public access block on $bucket"
  done
done
```

Immediate actions checklist:
1. Enable hardware MFA on all 25 root accounts
2. Enable CloudTrail in all accounts (multi-region, with log file validation)
3. Ship CloudTrail logs to YOUR existing Log Archive account via cross-account S3
4. Enable GuardDuty in all accounts and invite to your existing delegated admin
5. Block public S3 access at account level
6. Rotate all IAM access keys older than 90 days
7. Enable AWS Config in all accounts

**Phase 1: Assessment and Planning (Days 7-21)**

```
+------------------------------------------------------------------+
|                    ASSESSMENT MATRIX                               |
+------------------------------------------------------------------+
| Account  | Workloads | Compliance | Dependencies | Migration Risk |
|----------|-----------|------------|--------------|----------------|
| acq-01   | EKS prod  | HIPAA      | acq-02,03    | HIGH           |
| acq-02   | RDS (PHI) | HIPAA      | acq-01       | HIGH           |
| acq-03   | Lambda    | HIPAA      | acq-01,02    | HIGH           |
| acq-04   | Dev/Test  | None       | None         | LOW            |
| ...      | ...       | ...        | ...          | ...            |
+------------------------------------------------------------------+
```

Categorize accounts into migration waves:
- **Wave 1 (Days 21-40):** Low-risk dev/test accounts (10 accounts)
- **Wave 2 (Days 40-60):** Production non-HIPAA accounts (12 accounts)
- **Wave 3 (Days 60-85):** HIPAA accounts (3 accounts)
- **Buffer (Days 85-90):** Validation and remediation

**Phase 2: OU Structure Preparation**

```
Root
├── Security OU (existing)
│   ├── Log Archive
│   └── Audit
├── Infrastructure OU (existing)
│   ├── Network Hub
│   └── Shared Services
├── Workloads OU (existing)
│   ├── Production OU
│   │   └── [existing accounts]
│   └── Development OU
│       └── [existing accounts]
├── HIPAA OU (NEW - create before Wave 3)        ◄── Stricter controls
│   ├── HIPAA-Production OU
│   │   ├── acq-01
│   │   ├── acq-02
│   │   └── acq-03
│   └── HIPAA-NonProd OU
├── Acquisitions OU (NEW - staging area)          ◄── Temporary landing
│   ├── Wave-1 (dev/test)
│   └── Wave-2 (prod non-HIPAA)
└── Suspended OU (existing)
```

**Phase 3: Enrollment Process**

For each account in a wave:

```bash
# Step 1: Invite account to Organization
aws organizations invite-account-to-organization \
  --target Id="${ACCOUNT_ID}",Type=ACCOUNT \
  --notes "Acquisition integration - Wave 1"

# Step 2: After acceptance, move to Acquisitions OU (staging)
aws organizations move-account \
  --account-id "${ACCOUNT_ID}" \
  --source-parent-id "r-xxxx" \
  --destination-parent-id "ou-xxxx-acqstaging"

# Step 3: Enroll in Control Tower (via console or API)
# Control Tower will deploy:
#   - AWSControlTowerExecution role
#   - AWS Config rules
#   - CloudTrail org trail integration
#   - SCPs inherited from parent OU
```

**Phase 4: Progressive SCP Tightening**

Start with permissive SCPs on Acquisitions OU and tighten over time:

```json
// Week 1: Baseline SCP (Acquisitions OU) - audit mode
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyRootUsage",
      "Effect": "Deny",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "StringLike": {
          "aws:PrincipalArn": "arn:aws:iam::*:root"
        }
      }
    },
    {
      "Sid": "DenyLeaveOrg",
      "Effect": "Deny",
      "Action": "organizations:LeaveOrganization",
      "Resource": "*"
    },
    {
      "Sid": "RequireIMDSv2",
      "Effect": "Deny",
      "Action": "ec2:RunInstances",
      "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": {
        "StringNotEquals": {
          "ec2:MetadataHttpTokens": "required"
        }
      }
    }
  ]
}
```

```json
// Week 3: Add region restriction (after confirming workload regions)
{
  "Sid": "DenyNonApprovedRegions",
  "Effect": "Deny",
  "NotAction": [
    "iam:*",
    "organizations:*",
    "support:*",
    "sts:*"
  ],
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
```

**Phase 5: HIPAA OU - Stricter Controls and Network Isolation**

```json
// HIPAA OU SCP - additional restrictions
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyNonHIPAAServices",
      "Effect": "Deny",
      "Action": [
        "lightsail:*",
        "gamelift:*",
        "mechanicalturk:*"
      ],
      "Resource": "*"
    },
    {
      "Sid": "EnforceEncryption",
      "Effect": "Deny",
      "Action": "s3:PutObject",
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-server-side-encryption": "aws:kms"
        }
      }
    },
    {
      "Sid": "DenyUnencryptedTransport",
      "Effect": "Deny",
      "Action": "s3:*",
      "Resource": "*",
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    },
    {
      "Sid": "RestrictToHIPAARegions",
      "Effect": "Deny",
      "NotAction": [
        "iam:*",
        "organizations:*",
        "support:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": ["us-east-1", "us-west-2"]
        }
      }
    }
  ]
}
```

Network isolation for HIPAA accounts:

```
┌─────────────────────────────────────────────────────────┐
│                 Transit Gateway                           │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  ┌──────────────┐    ┌──────────────┐                   │
│  │ HIPAA Route  │    │ General Route│                   │
│  │   Table      │    │    Table     │                   │
│  └──────┬───────┘    └──────┬───────┘                   │
│         │                    │                           │
│  ┌──────▼───────┐    ┌──────▼───────┐                   │
│  │ HIPAA VPCs   │    │ General VPCs │                   │
│  │ (isolated)   │◄───┤ (NO route    │                   │
│  │              │ X  │  to HIPAA)   │                   │
│  └──────────────┘    └──────────────┘                   │
│         │                                                │
│  ┌──────▼───────┐                                       │
│  │ Inspection   │  (All traffic inspected via           │
│  │ VPC (NFW)    │   Network Firewall before egress)     │
│  └──────────────┘                                       │
└─────────────────────────────────────────────────────────┘
```

**Phase 6: Validation Criteria**

For each enrolled account, validate:

| Check | Method | Pass Criteria |
|-------|--------|---------------|
| CT Enrollment | CT Console | Status = Enrolled |
| Config Recording | `aws configservice describe-configuration-recorders` | Recording = true, all resource types |
| CloudTrail | `aws cloudtrail get-trail-status` | IsLogging = true, org trail |
| Guardrails | CT Console | 0 non-compliant mandatory guardrails |
| SCPs Applied | `aws organizations list-policies-for-target` | All expected SCPs attached |
| VPC Flow Logs | `aws ec2 describe-flow-logs` | Active for all VPCs |
| Root MFA | IAM credential report | mfa_active = true |
| Workload Health | Application health checks | All green, no errors |
| HIPAA Controls | AWS Audit Manager (HIPAA framework) | Assessment score > 95% |

**Why This Approach:**
- **Staging OU** prevents SCPs from immediately breaking workloads
- **Progressive tightening** gives teams time to remediate
- **HIPAA isolation** satisfies auditor requirements for network segmentation
- **Zero downtime** achieved by never modifying running workloads, only adding governance layers around them

| Interviewer Evaluating | Answer Demonstrates |
|----------------------|---------------------|
| Risk prioritization under time pressure | Immediate MFA/CloudTrail before org integration |
| Understanding of CT enrollment mechanics | Proper invitation, staging OU, phased enrollment |
| HIPAA compliance knowledge | Dedicated OU, encryption enforcement, network isolation, BAA awareness |
| SCP design skill | Progressive tightening, deny-list approach, condition keys |
| Operational maturity | Validation criteria, wave-based migration, rollback planning |
| Zero-downtime strategy | Staging OU absorbs SCP impact, validation before promotion |


---

## Scenario 2: Landing Zone Greenfield Design

### Question

> A new enterprise client wants to set up AWS from scratch. They have 5 business units (Payments, Retail, Logistics, Data Analytics, Corporate IT), need PCI-DSS compliance for the Payments unit, and plan to run 50+ applications over the next 2 years. Design the complete landing zone structure.

### Answer

**Complete OU Hierarchy Design**

```
Root (Full AWS Access SCP - managed by CT)
│
├── Security OU                          [CT-Managed, Mandatory]
│   ├── Log Archive Account              (centralized logging)
│   └── Audit Account                    (security tooling, delegated admin)
│
├── Infrastructure OU                    [Shared platform services]
│   ├── Network Hub Account              (Transit Gateway, DNS, egress)
│   ├── Shared Services Account          (CI/CD, artifact repos, AMI factory)
│   └── Identity Account                 (IdP connector, Permission Sets)
│
├── Policy Staging OU                    [Test SCPs before production]
│   └── Policy Test Account
│
├── Workloads OU                         [Non-regulated workloads]
│   ├── Retail OU
│   │   ├── retail-prod
│   │   ├── retail-staging
│   │   └── retail-dev
│   ├── Logistics OU
│   │   ├── logistics-prod
│   │   ├── logistics-staging
│   │   └── logistics-dev
│   ├── Data Analytics OU
│   │   ├── analytics-prod (data lake)
│   │   ├── analytics-staging
│   │   └── analytics-dev
│   └── Corporate IT OU
│       ├── corpit-prod
│       └── corpit-dev
│
├── PCI OU                               [Regulated - cardholder data]
│   ├── Payments-Production OU
│   │   ├── payments-prod-app
│   │   ├── payments-prod-data
│   │   └── payments-prod-tokenization
│   └── Payments-NonProd OU
│       ├── payments-staging
│       └── payments-dev
│
├── Sandbox OU                           [Innovation, time-boxed]
│   ├── sandbox-bu1
│   ├── sandbox-bu2
│   └── ...
│
├── Suspended OU                         [Decommissioned accounts]
│
└── Transitional OU                      [Temporary - new account staging]
```

**Why this structure:**
- **Separation of regulated workloads (PCI OU)** - different guardrail profile, easier audit scope
- **Per-BU OUs under Workloads** - allows BU-specific policies without affecting others
- **Policy Staging OU** - test SCP changes in isolation before applying broadly
- **Sandbox OU** - enables innovation without governance bypass; budget-capped
- **Separate prod/non-prod** under each BU - different blast radius, different guardrails

**Guardrail Strategy Per OU**

| OU | Mandatory (CT) | Strongly Recommended | Elective/Custom |
|---|---|---|---|
| Root | All CT mandatory (20+) | - | - |
| Security | CT mandatory | CT strongly recommended | Deny all except security services |
| Infrastructure | CT mandatory | CT strongly recommended | Restrict to infra services only |
| Workloads | CT mandatory | CT strongly recommended | Region restriction, deny dangerous services |
| PCI | CT mandatory | CT strongly recommended | Deny non-PCI services, enforce encryption, deny internet-facing resources without WAF, deny unencrypted storage |
| Sandbox | CT mandatory | Subset | Budget limit via SCP (deny expensive instances), auto-nuke after 7 days |

Custom SCPs by tier:

```json
// PCI OU - Custom SCP: Enforce encryption everywhere
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyUnencryptedEBS",
      "Effect": "Deny",
      "Action": "ec2:CreateVolume",
      "Resource": "*",
      "Condition": {
        "Bool": { "ec2:Encrypted": "false" }
      }
    },
    {
      "Sid": "DenyUnencryptedRDS",
      "Effect": "Deny",
      "Action": "rds:CreateDBInstance",
      "Resource": "*",
      "Condition": {
        "Bool": { "rds:StorageEncrypted": "false" }
      }
    },
    {
      "Sid": "DenyPublicRDS",
      "Effect": "Deny",
      "Action": "rds:CreateDBInstance",
      "Resource": "*",
      "Condition": {
        "Bool": { "rds:PubliclyAccessible": "true" }
      }
    },
    {
      "Sid": "DenyS3WithoutEncryption",
      "Effect": "Deny",
      "Action": "s3:PutObject",
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-server-side-encryption": "aws:kms"
        }
      }
    }
  ]
}
```

```json
// Sandbox OU - Custom SCP: Cost control
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyExpensiveInstances",
      "Effect": "Deny",
      "Action": "ec2:RunInstances",
      "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": {
        "ForAnyValue:StringLike": {
          "ec2:InstanceType": [
            "*.metal", "*.8xlarge", "*.12xlarge",
            "*.16xlarge", "*.24xlarge", "p*", "x*"
          ]
        }
      }
    },
    {
      "Sid": "DenyExpensiveServices",
      "Effect": "Deny",
      "Action": [
        "redshift:CreateCluster",
        "es:CreateElasticsearchDomain",
        "sagemaker:CreateNotebookInstance"
      ],
      "Resource": "*"
    }
  ]
}
```

**Networking Approach**

```
┌─────────────────────────────────────────────────────────────────────┐
│                        NETWORK HUB ACCOUNT                           │
│                                                                       │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │              AWS Transit Gateway (multi-region)               │    │
│  ├──────────┬──────────┬──────────┬──────────┬────────────────┤    │
│  │ Prod RT  │ NonProd  │  PCI RT  │ Shared   │  Inspection    │    │
│  │          │   RT     │(isolated)│ Svc RT   │     RT         │    │
│  └────┬─────┴────┬─────┴────┬─────┴────┬─────┴───────┬────────┘    │
│       │          │          │          │             │              │
│  ┌────▼────┐┌────▼────┐┌───▼─────┐┌───▼────┐  ┌────▼──────┐      │
│  │ Prod    ││ NonProd ││  PCI    ││ Shared │  │Inspection │      │
│  │ VPCs    ││  VPCs   ││  VPCs   ││  VPC   │  │VPC (NFW)  │      │
│  │(spoke)  ││(spoke)  ││(no peer)││(DNS,AD)│  │           │      │
│  └─────────┘└─────────┘└─────────┘└────────┘  └───────────┘      │
│                                                       │              │
│                                              ┌────────▼────────┐    │
│                                              │  Egress VPC     │    │
│                                              │  (NAT, Proxy)   │    │
│                                              └────────┬────────┘    │
│                                                       │              │
│                                              ┌────────▼────────┐    │
│                                              │   Internet GW    │    │
│                                              └─────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
```

Key networking decisions:
- **Centralized egress** - cost optimization, single point for inspection
- **PCI route table isolation** - PCI VPCs cannot route to non-PCI VPCs (compliance requirement)
- **AWS Network Firewall** in inspection VPC - stateful inspection, IDS/IPS
- **IPAM** for centralized IP allocation - prevents overlap as accounts scale
- **Route 53 Private Hosted Zones** shared from Network Hub account
- **VPC endpoints** in shared services VPC, shared via RAM

```hcl
# Terraform/CDK: IPAM pool structure
# Top-level pool: 10.0.0.0/8
#   ├── Production: 10.0.0.0/10
#   │   ├── PCI: 10.0.0.0/12
#   │   └── General Prod: 10.16.0.0/12
#   ├── Non-Production: 10.64.0.0/10
#   └── Sandbox: 10.128.0.0/10
```

**Account Vending (Account Factory)**

Use Control Tower Account Factory with customization:

```yaml
# account-factory-customization/manifest.yaml
resources:
  - name: custom-baseline
    resource_file: templates/baseline-stack.yaml
    deploy_method: stack_set
    deployment_targets:
      organizational_units:
        - Workloads
        - PCI
    parameters:
      - parameter_key: VPCCidr
        parameter_value: $[alfred_ssm_/org/ipam/next-cidr]
      - parameter_key: Environment
        parameter_value: $[alfred_account_tag_Environment]

  - name: security-baseline
    resource_file: templates/security-baseline.yaml
    deploy_method: stack_set
    deployment_targets:
      organizational_units:
        - Workloads
        - PCI
        - Infrastructure
    parameters:
      - parameter_key: SecurityAccountId
        parameter_value: "111111111111"
```

Account Factory Customization (AFC) deploys on every new account:
1. **VPC with IPAM-allocated CIDR** - auto-attached to Transit Gateway
2. **Security baseline** - GuardDuty member, Security Hub member, Config aggregation
3. **IAM Identity Center permission sets** mapped by OU
4. **Budget alerts** - per-account with BU-specific thresholds
5. **Tagging enforcement** - AWS Config rule for mandatory tags

**Beyond Base Control Tower - Customizations**

| Customization | Tool | Purpose |
|---|---|---|
| CfCT (Customizations for Control Tower) | CloudFormation StackSets | Deploy baselines, VPCs, IAM roles |
| Account Factory for Terraform (AFT) | Terraform pipelines | Account vending with Terraform |
| AWS Config Conformance Packs | Config + CT | PCI-DSS rule pack in PCI OU |
| Service Catalog | Portfolios per OU | Approved architectures (e.g., approved EKS patterns) |
| AWS Backup Policies | Organization policies | Centralized backup with separate vault in Security OU |
| Tag Policies | Organization policies | Enforce cost allocation tags |
| Delegated Administrator | Security Hub, GuardDuty, Macie | Audit account as delegated admin |
| IAM Identity Center | Multi-account access | SAML federation with corporate IdP |

**Day-2 Operations Setup:**
- **Proactive Controls** (CT proactive guardrails) - block non-compliant CloudFormation before deployment
- **AWS Audit Manager** - continuous PCI-DSS assessment for Payments OU
- **Detective** - automated investigation across all accounts
- **Account lifecycle automation** - Lambda-based account closure workflow when projects end

| Interviewer Evaluating | Answer Demonstrates |
|---|---|
| OU design principles | Separation by compliance boundary, not just org chart |
| Guardrail layering understanding | Different guardrail profiles per OU, progressive restriction |
| Network architecture at scale | Centralized egress, IPAM, TGW route table isolation |
| Account vending automation | AFC/AFT with baseline stacks, IPAM integration |
| PCI compliance architecture | Dedicated OU, network isolation, encryption enforcement |
| Thinking beyond CT defaults | CfCT, AFT, Config conformance packs, delegated admin |
| Scalability planning | IPAM, OU nesting, Service Catalog for governed self-service |


---

## Scenario 3: Guardrail Conflict Resolution

### Question

> A development team complains that newly applied guardrails are blocking their work. Specifically: (1) They need to use Amazon Macie, which has been restricted by an elective guardrail that denies data-classification services. (2) They need to deploy resources in ap-southeast-1 (Singapore) for a client with data residency requirements, but your region allow-list only permits US and EU regions. How do you handle this without compromising governance?

### Answer

**Principle: Governance Should Enable, Not Just Restrict**

The answer is NOT "tell the developers to find a workaround." The answer is to have a structured exception process that maintains governance intent while accommodating legitimate business needs.

**Step 1: Validate the Business Justification**

Before making any changes, establish legitimacy:

```
┌─────────────────────────────────────────────────────────────┐
│                 EXCEPTION REQUEST WORKFLOW                     │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  Developer Request                                            │
│       │                                                       │
│       ▼                                                       │
│  ┌─────────────┐    NO     ┌──────────────────┐             │
│  │ Valid biz   ├──────────►│ Deny - provide   │             │
│  │ justification│           │ alternative path │             │
│  └──────┬──────┘           └──────────────────┘             │
│         │ YES                                                 │
│         ▼                                                     │
│  ┌─────────────┐    NO     ┌──────────────────┐             │
│  │ Security    ├──────────►│ Deny - document  │             │
│  │ review pass?│           │ risk acceptance  │             │
│  └──────┬──────┘           └──────────────────┘             │
│         │ YES                                                 │
│         ▼                                                     │
│  ┌─────────────┐                                             │
│  │ Determine   │                                             │
│  │ exception   │                                             │
│  │ scope       │                                             │
│  └──────┬──────┘                                             │
│         │                                                     │
│         ▼                                                     │
│  ┌──────────────────────────────────────┐                    │
│  │ Options:                              │                    │
│  │  A) Move to different OU              │                    │
│  │  B) Create exception OU               │                    │
│  │  C) Modify SCP with conditions        │                    │
│  │  D) Use account-level override        │                    │
│  └──────────────────────────────────────┘                    │
└─────────────────────────────────────────────────────────────┘
```

**Step 2: Resolving the Macie Service Restriction**

Scenario: Elective guardrail denies data-classification services. Team legitimately needs Macie for their compliance workflow.

**Option A - SCP Condition-Based Exception (Preferred):**

```json
// BEFORE: Blanket deny
{
  "Sid": "DenyDataClassificationServices",
  "Effect": "Deny",
  "Action": [
    "macie2:*",
    "comprehend:*"
  ],
  "Resource": "*"
}

// AFTER: Deny with exception for specific accounts/roles
{
  "Sid": "DenyDataClassificationServices",
  "Effect": "Deny",
  "Action": [
    "macie2:*",
    "comprehend:*"
  ],
  "Resource": "*",
  "Condition": {
    "StringNotEquals": {
      "aws:PrincipalOrgPaths": [
        "o-orgid/r-rootid/ou-parentid/ou-exceptionouid/"
      ]
    }
  }
}
```

**Option B - Exception OU (Preferred for multiple accounts needing same exception):**

```
Workloads OU
├── Standard OU          (original guardrails)
│   ├── team-a-prod
│   └── team-b-prod
└── DataClassification-Enabled OU    (modified guardrails)
    └── team-c-prod                  (the requesting team)
```

The Exception OU inherits all parent SCPs but has the specific elective guardrail removed or modified. This is the cleanest approach because:
- No conditional logic complexity in SCPs
- Clear audit trail (account is in a specific OU for a documented reason)
- Easy to revoke (move account back)
- Other guardrails still fully apply

**Implementation:**

```bash
# 1. Create the exception OU under Workloads
aws organizations create-organizational-unit \
  --parent-id ou-xxxx-workloads \
  --name "DataClassification-Enabled"

# 2. Register the new OU with Control Tower
# (Console: Control Tower > Organization > Register OU)

# 3. Apply all SAME guardrails EXCEPT the data-classification deny
# Copy parent SCPs, remove the specific restriction

# 4. Add COMPENSATING controls for the exception:
#    - Enhanced CloudTrail logging for Macie API calls
#    - Config rule: macie-session-active (ensure Macie stays configured properly)
#    - Alert on Macie findings being suppressed

# 5. Move the account
aws organizations move-account \
  --account-id 222222222222 \
  --source-parent-id ou-xxxx-standard \
  --destination-parent-id ou-xxxx-dataclass
```

**Step 3: Resolving the Region Restriction**

This is higher risk. Region allow-lists exist for data residency, compliance, and cost control. Adding a region requires careful consideration.

**Assessment questions:**
1. Is the data residency requirement contractual or regulatory? (Verify with legal)
2. What services do they need in ap-southeast-1?
3. Does our security tooling (GuardDuty, Config, CloudTrail) support this region?
4. Do our network patterns (TGW, VPC) extend to this region?

**Solution: Account-Level Region Exception with Additional Controls**

```json
// DON'T: Add the region to the global allow-list (too broad)
// DO: Create a targeted exception for specific accounts

// SCP on the Exception OU or attached directly to account
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowApSoutheast1ForSpecificAccount",
      "Effect": "Deny",
      "NotAction": [
        "iam:*",
        "organizations:*",
        "support:*",
        "sts:*",
        "budgets:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": [
            "us-east-1",
            "us-west-2",
            "eu-west-1",
            "ap-southeast-1"
          ]
        }
      }
    }
  ]
}
```

**But with compensating controls:**

```json
// Additional SCP: Restrict WHICH services can be used in ap-southeast-1
{
  "Sid": "LimitServicesInAPSE1",
  "Effect": "Deny",
  "Action": [
    "ec2:RunInstances",
    "rds:CreateDBInstance",
    "s3:CreateBucket"
  ],
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "aws:RequestedRegion": "ap-southeast-1"
    },
    "StringNotLike": {
      "aws:PrincipalArn": "arn:aws:iam::*:role/ApprovedSingaporeDeployRole"
    }
  }
}
```

**Step 4: Governance Framework for Exceptions**

Establish a formal process so this doesn't become ad-hoc:

```yaml
# Exception Registry (stored in DynamoDB or Git)
exception_id: EXC-2024-042
requestor: team-c-lead@company.com
business_justification: "Client contract requires Macie for AU data classification"
security_review: APPROVED (2024-03-15, reviewed by: CISO)
exception_type: service_allowlist
scope: account 222222222222
compensating_controls:
  - Enhanced CloudTrail monitoring
  - Quarterly access review
  - Macie findings auto-escalation
expiry: 2025-03-15  # Annual review required
approval_chain:
  - platform_team: approved
  - security_team: approved
  - compliance_officer: approved
```

**Step 5: Communicate Back to the Development Team**

Key message: "We're enabling your requirement with appropriate controls, not blocking you."

Provide them:
1. Timeline for the exception to be active
2. Any constraints they must follow (e.g., specific IAM role for Singapore deployments)
3. Their responsibility (quarterly justification renewal)
4. Escalation path if they need further modifications

**Anti-Patterns to Avoid:**
- ❌ Adding exceptions directly to root-level SCPs
- ❌ Removing the guardrail entirely for everyone
- ❌ Giving the team OrganizationAdmin access to modify SCPs themselves
- ❌ Saying "no" without providing an alternative path
- ❌ Creating exceptions without expiry dates or review cycles

| Interviewer Evaluating | Answer Demonstrates |
|---|---|
| Balancing security with developer enablement | Structured exception process, not blanket deny or blanket allow |
| SCP design sophistication | Condition-based exceptions, OU-based scoping, least-privilege |
| Organizational maturity | Exception registry, expiry dates, compensating controls |
| Stakeholder management | Communication plan, developer experience consideration |
| Defense in depth | Compensating controls when primary control is relaxed |
| Understanding guardrail types | Knows difference between mandatory (cannot disable) vs elective |


---

## Scenario 4: Control Tower Drift and Recovery

### Question

> Your team discovers that someone manually modified the Log Archive S3 bucket policy, disabled AWS Config in 3 accounts, and created an OU outside of Control Tower. The Control Tower dashboard shows drift detected. Explain what happened, how you detect each type of drift, how to remediate, and how to prevent recurrence.

### Answer

**Understanding Control Tower Drift**

Control Tower drift occurs when the state of managed resources diverges from what Control Tower expects. CT monitors for drift but does NOT auto-remediate - it alerts and waits for administrator action.

**Types of Drift in This Scenario:**

```
┌─────────────────────────────────────────────────────────────────┐
│                    DRIFT CLASSIFICATION                           │
├──────────────────┬──────────────────────┬───────────────────────┤
│ Type             │ What Happened        │ Severity              │
├──────────────────┼──────────────────────┼───────────────────────┤
│ Managed Resource │ Log Archive bucket   │ CRITICAL - breaks     │
│ Modification     │ policy changed       │ centralized logging   │
├──────────────────┼──────────────────────┼───────────────────────┤
│ Guardrail Drift  │ Config disabled in   │ HIGH - detective      │
│ (Config-based)   │ 3 accounts           │ controls inactive     │
├──────────────────┼──────────────────────┼───────────────────────┤
│ Organizational   │ OU created outside   │ MEDIUM - unmanaged    │
│ Drift            │ Control Tower        │ resources in org      │
└──────────────────┴──────────────────────┴───────────────────────┘
```

**Detection Methods:**

**1. Log Archive Bucket Policy Modification**

How CT detects it:
- Control Tower uses AWS Config rule `aws-control-tower-ConfigBucketPolicy` 
- CloudTrail records `s3:PutBucketPolicy` API call
- CT checks bucket policy against expected baseline

Manual investigation:

```bash
# Find who modified the bucket policy
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=PutBucketPolicy \
  --start-time "2024-03-01" \
  --query 'Events[?contains(CloudTrailEvent, `aws-controltower-logs`)].{
    Time: EventTime, 
    User: Username, 
    Source: CloudTrailEvent}' \
  --output table

# Check current vs expected policy
aws s3api get-bucket-policy \
  --bucket aws-controltower-logs-AUDIT_ACCOUNT_ID-HOME_REGION \
  --query Policy --output text | python3 -m json.tool

# Compare with CT baseline (stored in CT internal state)
# Expected policy grants:
#   - config.amazonaws.com: PutObject (for Config delivery)
#   - cloudtrail.amazonaws.com: PutObject (for CloudTrail)
#   - Log Archive account: Full access
#   - Audit account: Read access
```

**2. AWS Config Disabled in 3 Accounts**

How CT detects it:
- SCP-based guardrail: `aws-control-tower-ConfigRuleEnabled` (detective)
- CT periodically checks Config recorder status via Config aggregator
- CloudTrail event: `config:StopConfigurationRecorder` or `config:DeleteConfigurationRecorder`

```bash
# Find which accounts have Config disabled
aws configservice describe-configuration-aggregators

# Query aggregator for non-compliant accounts
aws configservice get-aggregate-compliance-details-by-config-rule \
  --configuration-aggregator-name aws-controltower-GuardrailsComplianceAggregator \
  --config-rule-name AWSControlTower_AWS-GR_AUDIT_BUCKET_ENCRYPTION_ENABLED \
  --compliance-type NON_COMPLIANT \
  --query 'AggregateEvaluationResults[].{
    Account: EvaluationResultIdentifier.EvaluationResultQualifier.ResourceId,
    Region: EvaluationResultIdentifier.EvaluationResultQualifier.AwsRegion}'

# Check specific account's Config status
CREDS=$(aws sts assume-role \
  --role-arn "arn:aws:iam::TARGET_ACCOUNT:role/AWSControlTowerExecution" \
  --role-session-name "drift-investigation")

export AWS_ACCESS_KEY_ID=$(echo $CREDS | jq -r '.Credentials.AccessKeyId')
export AWS_SECRET_ACCESS_KEY=$(echo $CREDS | jq -r '.Credentials.SecretAccessKey')
export AWS_SESSION_TOKEN=$(echo $CREDS | jq -r '.Credentials.SessionToken')

aws configservice describe-configuration-recorder-status
# Expected: recording = true, lastStatus = SUCCESS
```

**3. OU Created Outside Control Tower**

How CT detects it:
- CT monitors Organizations for structural changes
- Any OU created via `organizations:CreateOrganizationalUnit` that wasn't done through CT is flagged
- CloudTrail event in management account

```bash
# List all OUs and identify unregistered ones
aws organizations list-organizational-units-for-parent \
  --parent-id r-xxxx

# Compare with CT-registered OUs
# CT Console: Organization page shows "Not registered" badge

# Find who created it
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=CreateOrganizationalUnit \
  --start-time "2024-03-01"
```

**Remediation Steps:**

```
┌────────────────────────────────────────────────────────────┐
│              REMEDIATION PRIORITY ORDER                      │
├────────────────────────────────────────────────────────────┤
│                                                              │
│  1. RE-ENABLE CONFIG (highest priority)                     │
│     └─► Without Config, you can't detect other issues       │
│                                                              │
│  2. FIX LOG ARCHIVE BUCKET POLICY                           │
│     └─► Restore centralized logging integrity               │
│                                                              │
│  3. REGISTER OR REMOVE ROGUE OU                             │
│     └─► Bring under governance or delete                    │
│                                                              │
│  4. ROOT CAUSE ANALYSIS                                     │
│     └─► Why did this happen? Fix the process                │
│                                                              │
└────────────────────────────────────────────────────────────┘
```

**Remediation 1: Re-enable AWS Config**

```bash
# Option A: Re-register the account with Control Tower (preferred)
# Console: Control Tower > Account > Re-register

# Option B: Manual fix via AWSControlTowerExecution role
for ACCOUNT_ID in 111111111111 222222222222 333333333333; do
  CREDS=$(aws sts assume-role \
    --role-arn "arn:aws:iam::${ACCOUNT_ID}:role/AWSControlTowerExecution" \
    --role-session-name "config-remediation")
  
  # Re-start the configuration recorder
  aws configservice start-configuration-recorder \
    --configuration-recorder-name default
  
  # Verify
  aws configservice describe-configuration-recorder-status \
    --query 'ConfigurationRecordersStatus[0].recording'
done
```

**Remediation 2: Restore Log Archive Bucket Policy**

```bash
# Option A: Use CT Landing Zone repair (CT 3.0+)
# Console: Control Tower > Landing zone settings > Repair

# Option B: Manual restore
# Get the expected policy from CT documentation / backup
aws s3api put-bucket-policy \
  --bucket aws-controltower-logs-AUDIT_ACCT-HOME_REGION \
  --policy file://expected-log-archive-policy.json
```

```json
// expected-log-archive-policy.json (baseline)
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSSLRequestsOnly",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::aws-controltower-logs-AUDIT_ACCT-REGION",
        "arn:aws:s3:::aws-controltower-logs-AUDIT_ACCT-REGION/*"
      ],
      "Condition": {
        "Bool": { "aws:SecureTransport": "false" }
      }
    },
    {
      "Sid": "AllowCloudTrailWrite",
      "Effect": "Allow",
      "Principal": { "Service": "cloudtrail.amazonaws.com" },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::aws-controltower-logs-AUDIT_ACCT-REGION/o-orgid/AWSLogs/*/*",
      "Condition": {
        "StringEquals": { "s3:x-amz-acl": "bucket-owner-full-control" }
      }
    },
    {
      "Sid": "AllowCloudTrailBucketACL",
      "Effect": "Allow",
      "Principal": { "Service": "cloudtrail.amazonaws.com" },
      "Action": "s3:GetBucketAcl",
      "Resource": "arn:aws:s3:::aws-controltower-logs-AUDIT_ACCT-REGION"
    },
    {
      "Sid": "AllowConfigWrite",
      "Effect": "Allow",
      "Principal": { "Service": "config.amazonaws.com" },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::aws-controltower-logs-AUDIT_ACCT-REGION/o-orgid/AWSLogs/*/Config/*",
      "Condition": {
        "StringEquals": { "s3:x-amz-acl": "bucket-owner-full-control" }
      }
    }
  ]
}
```

**Remediation 3: Handle Rogue OU**

```bash
# Option A: Register the OU with Control Tower (if it should exist)
# Console: Control Tower > Organization > Select OU > Register

# Option B: Delete the OU (if it was created in error)
# First, move any accounts out
aws organizations list-accounts-for-parent --parent-id ou-xxxx-rogue

# Move accounts to appropriate OU
aws organizations move-account \
  --account-id ACCOUNT \
  --source-parent-id ou-xxxx-rogue \
  --destination-parent-id ou-xxxx-correct

# Delete empty OU
aws organizations delete-organizational-unit \
  --organizational-unit-id ou-xxxx-rogue
```

**After remediation, resolve drift in CT:**
```bash
# CT Dashboard: Click "Resolve drift" or "Re-register" for each item
# For Landing Zone level drift: Update/Repair landing zone
```

**Prevention - How to Stop This From Happening Again:**

**1. SCP to protect CT-managed resources:**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyModificationOfConfigRecorder",
      "Effect": "Deny",
      "Action": [
        "config:StopConfigurationRecorder",
        "config:DeleteConfigurationRecorder",
        "config:DeleteDeliveryChannel",
        "config:PutConfigurationRecorder"
      ],
      "Resource": "*",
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
      "Sid": "DenyModificationOfCTLogBuckets",
      "Effect": "Deny",
      "Action": [
        "s3:PutBucketPolicy",
        "s3:DeleteBucketPolicy",
        "s3:DeleteBucket",
        "s3:PutEncryptionConfiguration"
      ],
      "Resource": [
        "arn:aws:s3:::aws-controltower-logs-*",
        "arn:aws:s3:::aws-controltower-s3-access-logs-*"
      ],
      "Condition": {
        "StringNotLike": {
          "aws:PrincipalArn": [
            "arn:aws:iam::*:role/AWSControlTowerExecution"
          ]
        }
      }
    },
    {
      "Sid": "DenyOUCreationOutsideCT",
      "Effect": "Deny",
      "Action": [
        "organizations:CreateOrganizationalUnit",
        "organizations:DeleteOrganizationalUnit"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotLike": {
          "aws:PrincipalArn": [
            "arn:aws:iam::*:role/AWSControlTowerAdmin",
            "arn:aws:iam::*:role/AWSServiceRoleForControlTower"
          ]
        }
      }
    }
  ]
}
```

**2. Monitoring and Alerting:**

```yaml
# EventBridge rule for CT drift detection
Resources:
  DriftDetectionRule:
    Type: AWS::Events::Rule
    Properties:
      Description: Alert on Control Tower drift events
      EventPattern:
        source:
          - aws.controltower
        detail-type:
          - AWS Service Event via CloudTrail
        detail:
          eventName:
            - CreateOrganizationalUnit
            - UpdateOrganizationalUnit
            - DeleteOrganizationalUnit
          userIdentity:
            invokedBy:
              - anything-other-than: controltower.amazonaws.com
      Targets:
        - Arn: !Ref DriftAlertSNSTopic
          Id: drift-alert

  ConfigDisabledRule:
    Type: AWS::Events::Rule
    Properties:
      Description: Alert when Config recorder is stopped
      EventPattern:
        source:
          - aws.config
        detail-type:
          - AWS API Call via CloudTrail
        detail:
          eventName:
            - StopConfigurationRecorder
            - DeleteConfigurationRecorder
      Targets:
        - Arn: !Ref CriticalAlertSNSTopic
          Id: config-disabled-alert
```

**3. Access Control:**

- Restrict management account access to < 5 people
- Use break-glass procedure for management account access
- All management account actions require approval workflow
- IAM Identity Center: No persistent admin access; use time-boxed elevated access

**Root Cause Analysis Template:**

```
┌─────────────────────────────────────────────────────┐
│           ROOT CAUSE ANALYSIS                        │
├──────────────────┬──────────────────────────────────┤
│ What happened    │ [Person/automation] modified      │
│                  │ [resource] at [time]              │
├──────────────────┼──────────────────────────────────┤
│ Why it happened  │ Insufficient preventive controls  │
│                  │ on CT-managed resources            │
├──────────────────┼──────────────────────────────────┤
│ Impact           │ Logging gap of X hours            │
│                  │ Config recording gap of X days     │
├──────────────────┼──────────────────────────────────┤
│ Remediation      │ Restored all resources to         │
│                  │ expected state                     │
├──────────────────┼──────────────────────────────────┤
│ Prevention       │ 1. Added preventive SCPs          │
│                  │ 2. Added EventBridge alerts        │
│                  │ 3. Restricted mgmt acct access     │
│                  │ 4. Quarterly drift scan schedule   │
└──────────────────┴──────────────────────────────────┘
```

| Interviewer Evaluating | Answer Demonstrates |
|---|---|
| Understanding of CT drift types | Clearly distinguishes managed resource, guardrail, and organizational drift |
| Investigation methodology | Uses CloudTrail, Config aggregator, systematic approach |
| Remediation prioritization | Config first (restores detection), then logging, then structure |
| Prevention mindset | Preventive SCPs, monitoring, access control - defense in depth |
| Incident response maturity | RCA template, impact assessment, communication |
| CT internals knowledge | Knows which roles CT uses, how it monitors, repair mechanisms |


---

## Scenario 5: Migrating from Custom Landing Zone to Control Tower

### Question

> Your company has a custom-built landing zone with AWS Organizations, 40 custom SCPs, a custom logging pipeline (CloudTrail to S3 to Splunk), and custom account vending via Step Functions. 150 accounts across 12 OUs. Leadership wants to adopt Control Tower for managed governance, reduced operational overhead, and access to CT features like Account Factory and managed guardrails. The team is worried about disruption. What's the migration strategy?

### Answer

**Why This Migration is Complex:**

Control Tower makes assumptions about your Organization structure:
- It expects to manage the Log Archive and Audit accounts
- It deploys its own CloudTrail (org trail), Config rules, and SCPs
- It expects specific OU structures (Security OU at minimum)
- It will attempt to register existing OUs and accounts

Conflicts arise when:
- Custom SCPs overlap or conflict with CT guardrails
- Custom CloudTrail configurations conflict with CT's org trail
- Custom Config rules overlap with CT detective guardrails
- Account baselines differ from what CT expects

**Migration Architecture:**

```
┌──────────────────────────────────────────────────────────────────┐
│                    MIGRATION PHASES                                │
│                                                                    │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐     │
│  │  Phase 1 │──►│  Phase 2 │──►│  Phase 3 │──►│  Phase 4 │     │
│  │Assessment│   │  CT Setup│   │  Gradual │   │  Cutover │     │
│  │& Planning│   │  (Coexist│   │  Account │   │  & Decom │     │
│  │(2 weeks) │   │  2 weeks)│   │  Enroll  │   │  (2 wks) │     │
│  └──────────┘   └──────────┘   │ (8 weeks)│   └──────────┘     │
│                                  └──────────┘                     │
│                                                                    │
│  Total Timeline: ~14 weeks for 150 accounts                       │
└──────────────────────────────────────────────────────────────────┘
```

**Phase 1: Assessment and Planning (Weeks 1-2)**

**1.1 Inventory current state:**

```bash
#!/bin/bash
# Comprehensive landing zone audit

echo "=== Organization Structure ==="
aws organizations list-roots
aws organizations list-organizational-units-for-parent --parent-id r-xxxx

echo "=== All SCPs ==="
aws organizations list-policies --filter SERVICE_CONTROL_POLICY \
  --query 'Policies[].{Id:Id, Name:Name}' --output table

echo "=== SCP Attachments ==="
for SCP_ID in $(aws organizations list-policies \
  --filter SERVICE_CONTROL_POLICY \
  --query 'Policies[].Id' --output text); do
  echo "--- SCP: $SCP_ID ---"
  aws organizations list-targets-for-policy --policy-id "$SCP_ID"
done

echo "=== CloudTrail Configuration ==="
aws cloudtrail describe-trails --query 'trailList[].{
  Name:Name, IsOrg:IsOrganizationTrail, 
  Bucket:S3BucketName, IsMultiRegion:IsMultiRegionTrail}'

echo "=== Config Rules (sample account) ==="
aws configservice describe-config-rules \
  --query 'ConfigRules[].{Name:ConfigRuleName, Source:Source.Owner}'

echo "=== Account Count ==="
aws organizations list-accounts --query 'length(Accounts[])'
```

**1.2 Compatibility Matrix:**

| Current Component | CT Equivalent | Conflict? | Resolution |
|---|---|---|---|
| Custom org trail (all-regions) | CT org trail | YES - duplicate trails | Keep both during migration, decom custom after |
| Custom Config rules (25 rules) | CT detective guardrails | PARTIAL - 15 overlap | Map overlaps, keep unique custom rules |
| Custom SCPs (40 policies) | CT preventive guardrails | PARTIAL - 8 overlap | Merge/deduplicate |
| Custom logging (S3 to Splunk) | CT Log Archive | YES - parallel logging | Integrate: CT Log Archive feeds Splunk |
| Step Functions account vending | Account Factory | YES - replacement | Migrate to Account Factory + AFC |
| Custom Security OU | CT Security OU | COMPATIBLE | Rename if needed |
| 12 custom OUs | CT-registered OUs | COMPATIBLE | Register progressively |

**1.3 SCP Conflict Analysis:**

```python
#!/usr/bin/env python3
"""
Analyze custom SCPs against Control Tower guardrails
to identify conflicts and overlaps.
"""
import json
import boto3

def analyze_scp_conflicts(custom_scps, ct_guardrails):
    """
    Compare custom SCPs with CT guardrails to find:
    - Overlaps (same deny, can deduplicate)
    - Conflicts (custom allows what CT denies)
    - Gaps (CT covers what custom doesn't)
    """
    conflicts = []
    overlaps = []
    
    for custom in custom_scps:
        for guardrail in ct_guardrails:
            custom_actions = set(custom.get('Action', []))
            guardrail_actions = set(guardrail.get('Action', []))
            
            overlap = custom_actions & guardrail_actions
            if overlap:
                if custom['Effect'] == guardrail['Effect']:
                    overlaps.append({
                        'custom_sid': custom.get('Sid'),
                        'guardrail': guardrail.get('Sid'),
                        'actions': list(overlap),
                        'resolution': 'DEDUPLICATE - remove from custom SCP'
                    })
                else:
                    conflicts.append({
                        'custom_sid': custom.get('Sid'),
                        'guardrail': guardrail.get('Sid'),
                        'actions': list(overlap),
                        'resolution': 'CONFLICT - custom SCP must be modified'
                    })
    
    return {'conflicts': conflicts, 'overlaps': overlaps}
```

**Phase 2: Control Tower Setup - Coexistence Mode (Weeks 3-4)**

**2.1 Enable Control Tower on existing Organization:**

Key decision: CT can be enabled on an EXISTING organization. You don't need a new one.

```
Pre-requisites:
1. Management account must have:
   - No AWS Config recorder running (CT will create its own)
   - Trusted access enabled for CT service principals
   
2. Designate or create:
   - Log Archive account (can use existing, CT will configure it)
   - Audit account (can use existing security tooling account)
   
3. Create Security OU if not exists (CT requires it)
```

```bash
# Enable trusted access for Control Tower dependencies
aws organizations enable-aws-service-access \
  --service-principal controltower.amazonaws.com
aws organizations enable-aws-service-access \
  --service-principal config-multiaccountsetup.amazonaws.com
aws organizations enable-aws-service-access \
  --service-principal cloudtrail.amazonaws.com
```

**2.2 Launch Control Tower (Console-driven):**

CT Setup wizard configuration:
- Home Region: us-east-1 (match existing primary region)
- Log Archive Account: [existing-log-account-id]
- Audit Account: [existing-security-account-id]  
- Governed Regions: Start with SUBSET (don't enable all regions yet)
- KMS encryption: Enable with existing key

**CRITICAL: Do NOT register all OUs immediately.** CT will only manage the Security OU initially.

```
Post-CT-Setup state:
                                                    
Root                                                
├── Security OU ◄──── [CT MANAGED - enrolled]       
│   ├── Log Archive   (CT configured)               
│   └── Audit         (CT configured)               
├── OU-1 ◄─────────── [NOT registered with CT]     
│   ├── account-1     (custom SCPs still apply)     
│   └── account-2                                   
├── OU-2 ◄─────────── [NOT registered with CT]     
│   └── ...                                         
└── ...                                             
                                                    
Custom SCPs: Still attached and functioning         
Custom CloudTrail: Still running (parallel with CT) 
Custom Config: Still running (parallel with CT)     
```

**2.3 Resolve logging coexistence:**

```
┌────────────────────────────────────────────────────────────┐
│              LOGGING ARCHITECTURE (TRANSITION)               │
│                                                              │
│  ┌─────────────┐     ┌─────────────────────────┐           │
│  │ CT Org Trail│────►│ CT Log Archive Bucket    │           │
│  │ (new)       │     │ (managed by CT)          │──┐       │
│  └─────────────┘     └─────────────────────────┘  │       │
│                                                     │       │
│  ┌─────────────┐     ┌─────────────────────────┐  │       │
│  │Custom Trail │────►│ Custom S3 Bucket         │  │       │
│  │(existing)   │     │ (existing)               │──┼──►Splunk
│  └─────────────┘     └─────────────────────────┘  │       │
│                                                     │       │
│  Strategy: Run both during migration.               │       │
│  Add S3 event notification on CT Log Archive        │       │
│  bucket to feed existing Splunk pipeline.           │       │
│  After validation, decommission custom trail.       │       │
└────────────────────────────────────────────────────────────┘
```

```bash
# Configure CT Log Archive bucket to feed Splunk
# Option 1: S3 replication from CT bucket to existing Splunk-ingestion bucket
aws s3api put-bucket-replication \
  --bucket aws-controltower-logs-XXXX-us-east-1 \
  --replication-configuration file://replication-config.json

# Option 2: EventBridge rule on S3 object creation -> SQS -> Splunk HEC
```

**Phase 3: Gradual Account Enrollment (Weeks 5-12)**

**3.1 Enrollment waves:**

```
Wave 0 (Week 5):     Sandbox/Dev OUs (lowest risk, 20 accounts)
Wave 1 (Week 6-7):   Non-prod workload OUs (40 accounts)
Wave 2 (Week 8-9):   Production workload OUs (50 accounts)
Wave 3 (Week 10-11): Regulated/sensitive OUs (30 accounts)
Wave 4 (Week 12):    Infrastructure OUs (10 accounts)
```

**3.2 Per-wave enrollment process:**

```bash
# For each OU in the wave:

# Step 1: Pre-enrollment SCP reconciliation
# Remove custom SCPs that overlap with CT guardrails
# Keep custom SCPs that add value beyond CT

# Step 2: Register the OU with Control Tower
# Console: CT > Organization > Select OU > Register
# This triggers CT to:
#   - Deploy AWSControlTowerExecution role to all accounts in OU
#   - Enable Config recording (CT-managed)
#   - Apply CT guardrails (detective + preventive)
#   - Enroll accounts in CT governance

# Step 3: Validate each account
for ACCOUNT_ID in $(aws organizations list-accounts-for-parent \
  --parent-id ou-xxxx-target --query 'Accounts[].Id' --output text); do
  
  echo "Validating account: $ACCOUNT_ID"
  
  # Check CT enrollment status
  aws controltower list-enabled-controls \
    --target-identifier "arn:aws:organizations::MGMT:ou/o-org/ou-xxxx"
  
  # Check workload health (application-specific)
  # Run smoke tests against the account's workloads
  
  # Check for SCP conflicts (any access denied errors)
  aws cloudtrail lookup-events \
    --lookup-attributes AttributeKey=EventName,AttributeValue=* \
    --start-time "$(date -d '-1 hour' -Iseconds)" \
    --query 'Events[?contains(CloudTrailEvent, `AccessDenied`)].CloudTrailEvent'
done
```

**3.3 SCP Migration Strategy:**

```
┌───────────────────────────────────────────────────────────────┐
│               SCP DEDUPLICATION STRATEGY                        │
├───────────────────────────────────────────────────────────────┤
│                                                                 │
│  Custom SCP Pool (40 SCPs)                                     │
│  ┌─────────────────────────────────────────────┐               │
│  │                                             │               │
│  │  ┌───────────┐  ┌───────────┐  ┌────────┐ │               │
│  │  │ Overlap   │  │  Unique   │  │Conflict│ │               │
│  │  │ with CT   │  │  Custom   │  │with CT │ │               │
│  │  │ (15 SCPs) │  │ (17 SCPs) │  │(8 SCPs)│ │               │
│  │  └─────┬─────┘  └─────┬─────┘  └───┬────┘ │               │
│  │        │               │             │      │               │
│  └────────┼───────────────┼─────────────┼──────┘               │
│           │               │             │                       │
│           ▼               ▼             ▼                       │
│      REMOVE          KEEP AS       MODIFY                      │
│    (CT handles)    custom SCPs   (resolve conflict)            │
│                   alongside CT                                  │
└───────────────────────────────────────────────────────────────┘
```

```json
// Example: Custom SCP that CONFLICTS with CT
// Custom SCP allows Config modifications (for custom automation)
// CT guardrail denies Config modifications
// Resolution: Modify custom SCP to scope the allow to specific roles

// BEFORE (conflicts with CT):
{
  "Sid": "AllowConfigManagement",
  "Effect": "Allow",
  "Action": "config:*",
  "Resource": "*"
}

// AFTER (coexists with CT):
// Remove this statement entirely - CT manages Config now
// Custom automation must use AWSControlTowerExecution role
```

**Phase 4: Cutover and Decommission (Weeks 13-14)**

**4.1 Decommission custom components:**

```bash
# 1. Disable custom CloudTrail (after validating CT trail covers everything)
aws cloudtrail stop-logging --name custom-org-trail
# Wait 7 days, validate Splunk still receiving from CT trail
aws cloudtrail delete-trail --name custom-org-trail

# 2. Remove overlapping custom SCPs
for SCP_ID in $(cat overlapping-scps.txt); do
  # First detach from all targets
  for TARGET in $(aws organizations list-targets-for-policy \
    --policy-id "$SCP_ID" --query 'Targets[].TargetId' --output text); do
    aws organizations detach-policy \
      --policy-id "$SCP_ID" \
      --target-id "$TARGET"
  done
  # Then delete
  aws organizations delete-policy --policy-id "$SCP_ID"
done

# 3. Decommission custom account vending (Step Functions)
# - Redirect new account requests to Account Factory
# - Keep Step Functions disabled (not deleted) for 30 days as rollback
aws stepfunctions update-state-machine \
  --state-machine-arn arn:aws:states:us-east-1:MGMT:stateMachine:AccountVending \
  --definition '{"Comment":"DISABLED - migrated to CT Account Factory","StartAt":"Disabled","States":{"Disabled":{"Type":"Fail","Error":"DISABLED","Cause":"Use Control Tower Account Factory"}}}'

# 4. Clean up custom Config rules that CT now handles
# (per-account cleanup via StackSets)
```

**4.2 Post-migration validation:**

```bash
# Comprehensive validation script
echo "=== Control Tower Status ==="
# All OUs registered
# All accounts enrolled
# Zero drift detected

echo "=== Guardrail Compliance ==="
aws controltower list-enabled-controls \
  --target-identifier "arn:aws:organizations::MGMT:ou/o-org/ou-root"

echo "=== Logging Validation ==="
# Verify CT trail delivers to Log Archive
# Verify Splunk receives from CT Log Archive bucket
# Verify no gaps in log delivery

echo "=== SCP Audit ==="
# Remaining custom SCPs don't conflict
# All CT-managed SCPs active
aws organizations list-policies --filter SERVICE_CONTROL_POLICY

echo "=== Account Factory Test ==="
# Vend a test account via Account Factory
# Verify it gets full baseline (VPC, IAM, Config, etc.)
```

**Rollback Strategy:**

```
If issues detected during any wave:

1. STOP enrollment of remaining accounts in that wave
2. The already-enrolled accounts STAY enrolled (CT enrollment is non-destructive)
3. Investigate the issue:
   - SCP conflict? -> Modify custom SCP
   - Config conflict? -> Resolve recorder settings  
   - Workload broken? -> Check CloudTrail for AccessDenied
4. Fix and resume

Full rollback (nuclear option - never needed if phased properly):
- Deregister OUs from CT (removes CT guardrails)
- Re-attach custom SCPs
- CT components remain but become inert on deregistered OUs
```

**Key Decisions and Rationale:**

| Decision | Rationale |
|---|---|
| Enable CT on existing org (not new org) | Avoids moving 150 accounts between organizations |
| Don't register all OUs at once | Limits blast radius of any CT conflicts |
| Run dual CloudTrail during migration | Zero logging gaps during transition |
| Keep unique custom SCPs | CT guardrails don't cover everything; custom policies add value |
| Sandbox/Dev OUs first | Lowest risk, highest tolerance for issues |
| Infrastructure OUs last | Highest blast radius if something breaks |

| Interviewer Evaluating | Answer Demonstrates |
|---|---|
| Migration planning at scale | Phased approach, wave-based, clear timeline for 150 accounts |
| Risk management | Dual-running systems, rollback strategy, validation gates |
| CT internals understanding | Knows CT can overlay existing org, doesn't require greenfield |
| SCP expertise | Conflict analysis, deduplication strategy, coexistence approach |
| Operational continuity | Logging continuity, no governance gaps during migration |
| Pragmatism | Keeps custom components that add value, doesn't force 100% CT |
| Communication skills | Clear phased plan that could be presented to leadership |

