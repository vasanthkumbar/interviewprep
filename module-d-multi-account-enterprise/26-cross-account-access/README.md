# Cross-Account Access: Role Assumption, Resource Policies, and RAM

## Table of Contents
- [What It Is & Why It Matters](#1-what-it-is--why-it-matters)
- [IAM Role Assumption (AssumeRole)](#2-mechanism-1-iam-role-assumption-assumerole)
- [Resource Policies](#3-mechanism-2-resource-policies)
- [RAM (Resource Access Manager)](#4-mechanism-3-ram-resource-access-manager)
- [VPC Sharing (Advanced RAM)](#5-vpc-sharing-advanced-ram)
- [How All Three Work Together](#6-how-all-three-work-together)
- [Security Considerations](#7-security-considerations)
- [Architecture Decisions](#8-architecture-decisions-table)
- [Interview-Ready Talking Points](#9-interview-ready-talking-points)
- [References](#10-references)

---

## 1. What It Is & Why It Matters

In a multi-account AWS architecture (Landing Zone, Control Tower), workloads are isolated into
separate accounts for blast radius reduction, billing separation, and least-privilege boundaries.
However, legitimate cross-account communication is essential:

- CI/CD pipelines deploying to workload accounts
- Centralized logging/security tools reading from all accounts
- Shared networking infrastructure (Transit Gateways, DNS)
- Data lake accounts consuming data from producer accounts
- Human operators investigating incidents across accounts

AWS provides **three distinct mechanisms** for cross-account access:

### Mechanism Overview Table

| Mechanism | How It Works | Identity Context | Best For |
|-----------|-------------|-----------------|----------|
| **IAM Role Assumption** | Caller assumes a role in target account via STS; gets temporary credentials with target account identity | Switches to target account principal | Actions requiring target-account identity; human access; CI/CD |
| **Resource Policies** | Resource in target account grants access to external principal; caller keeps own identity | Stays as source account principal | S3, KMS, SQS, SNS, Lambda, ECR; simple data sharing |
| **RAM (Resource Access Manager)** | AWS-native sharing; resource appears as if local to consuming account | N/A (resource is shared natively) | Networking (TGW, subnets), Route53 Resolver, Aurora, IPAM |

### When Each Mechanism Applies

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Cross-Account Access Decision                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  Does the service support RAM sharing?                                │
│      YES → Use RAM (simplest, resource appears local)                 │
│      NO  ↓                                                            │
│                                                                       │
│  Do you need to perform ACTIONS in the other account?                 │
│      YES → Use IAM Role Assumption (AssumeRole)                       │
│      NO  ↓                                                            │
│                                                                       │
│  Does the resource support resource-based policies?                   │
│      YES → Use Resource Policy (caller keeps own identity)            │
│      NO  → Use IAM Role Assumption                                    │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Mechanism 1: IAM Role Assumption (AssumeRole)

## Example diagram:
<img width="1256" height="714" alt="image" src="https://github.com/user-attachments/assets/d9593e19-b6dd-4a16-8d92-ba120b544274" />


### Conceptual Flow

```
┌─────────────────────┐                              ┌─────────────────────┐
│   SOURCE ACCOUNT    │                              │   TARGET ACCOUNT    │
│   (111111111111)    │                              │   (222222222222)    │
│                     │                              │                     │
│  ┌───────────────┐  │    1. AssumeRole Request     │  ┌───────────────┐  │
│  │ IAM Principal │──┼──────────────────────────────┼─>│  IAM Role     │  │
│  │ (User/Role)   │  │                              │  │  (TrustPolicy)│  │
│  └───────────────┘  │    2. STS validates:         │  └───────────────┘  │
│         │           │       - Caller has iam:      │         │           │
│         │           │         AssumeRole perm      │         │           │
│         │           │       - Trust policy allows  │         │           │
│         │           │         the caller           │         │           │
│         ▼           │                              │         ▼           │
│  ┌───────────────┐  │    3. Temp Credentials       │  ┌───────────────┐  │
│  │ Temp Creds    │<─┼──────────────────────────────┼──│     STS       │  │
│  │ (AccessKey,   │  │    (AccessKeyId,             │  │               │  │
│  │  SecretKey,   │  │     SecretAccessKey,         │  └───────────────┘  │
│  │  Token)       │  │     SessionToken)            │                     │
│  └───────────────┘  │                              │                     │
│         │           │                              │                     │
│         │           │    4. API calls with temp     │  ┌───────────────┐  │
│         └───────────┼──────────────────────────────┼─>│  Resources    │  │
│                     │       creds (identity is      │  │  (S3, EC2,    │  │
│                     │       now the assumed role)   │  │   Lambda...)  │  │
│                     │                              │  └───────────────┘  │
└─────────────────────┘                              └─────────────────────┘
```

### Two-Sided Permission Model (BOTH Must Allow)

**Critical concept**: Cross-account role assumption requires permissions on BOTH sides:

```
┌──────────────────────────────┐     ┌──────────────────────────────┐
│     SOURCE ACCOUNT SIDE      │     │     TARGET ACCOUNT SIDE      │
│                              │     │                              │
│  IAM Policy on the caller:   │     │  Trust Policy on the role:   │
│  "Can I call AssumeRole      │     │  "Who am I willing to let    │
│   on that role ARN?"         │     │   assume me?"                │
│                              │     │                              │
│  {                           │     │  {                           │
│    "Effect": "Allow",        │     │    "Effect": "Allow",        │
│    "Action": "sts:AssumeRole"│     │    "Action":"sts:AssumeRole",│
│    "Resource": "arn:aws:iam  │     │    "Principal": {            │
│      ::222222222222:role/     │     │      "AWS": "arn:aws:iam::   │
│      DeployRole"             │     │      111111111111:role/       │
│  }                           │     │      CICDRole"               │
│                              │     │    }                         │
│  (Attached to calling        │     │  }                           │
│   user/role in source acct)  │     │  (On the role being assumed) │
└──────────────────────────────┘     └──────────────────────────────┘

               BOTH must evaluate to Allow for AssumeRole to succeed
```

### Full Python Example: CI/CD Pipeline Cross-Account Deployment

```python
"""
CI/CD Pipeline: Deploy CloudFormation stack to target account.
Pipeline runs in Tooling Account (111111111111).
Deploys to Production Account (222222222222).
"""

import boto3
import json
from botocore.exceptions import ClientError

# --- Configuration ---
TARGET_ACCOUNT_ID = "222222222222"
DEPLOY_ROLE_NAME = "PlatformCICDDeployRole"
DEPLOY_ROLE_ARN = f"arn:aws:iam::{TARGET_ACCOUNT_ID}:role/{DEPLOY_ROLE_NAME}"
SESSION_NAME = "cicd-pipeline-deploy"
REGION = "eu-west-1"


def assume_cross_account_role(role_arn: str, session_name: str, 
                               external_id: str = None) -> boto3.Session:
    """
    Assume a role in a target account and return a boto3 Session
    with the temporary credentials.
    """
    sts_client = boto3.client("sts", region_name=REGION)
    
    assume_params = {
        "RoleArn": role_arn,
        "RoleSessionName": session_name,
        "DurationSeconds": 3600,  # 1 hour max for role chaining
    }
    
    # ExternalId prevents confused deputy when third parties assume roles
    if external_id:
        assume_params["ExternalId"] = external_id
    
    try:
        response = sts_client.assume_role(**assume_params)
    except ClientError as e:
        if e.response["Error"]["Code"] == "AccessDenied":
            raise PermissionError(
                f"Cannot assume {role_arn}. Check:\n"
                f"  1. Caller has sts:AssumeRole permission for this ARN\n"
                f"  2. Role trust policy allows this caller\n"
                f"  3. Any conditions (ExternalId, OrgID) are satisfied"
            ) from e
        raise
    
    credentials = response["Credentials"]
    
    # Create a new session with the assumed role credentials
    return boto3.Session(
        aws_access_key_id=credentials["AccessKeyId"],
        aws_secret_access_key=credentials["SecretAccessKey"],
        aws_session_token=credentials["SessionToken"],
        region_name=REGION,
    )


def deploy_stack(session: boto3.Session, stack_name: str, 
                  template_url: str, parameters: list) -> str:
    """Deploy/update a CloudFormation stack in the target account."""
    cfn = session.client("cloudformation")
    
    try:
        # Try update first
        response = cfn.update_stack(
            StackName=stack_name,
            TemplateURL=template_url,
            Parameters=parameters,
            Capabilities=["CAPABILITY_NAMED_IAM"],
            Tags=[
                {"Key": "ManagedBy", "Value": "Platform-CICD"},
                {"Key": "Pipeline", "Value": SESSION_NAME},
            ],
        )
        print(f"Updating stack: {response['StackId']}")
        return response["StackId"]
    except ClientError as e:
        if "No updates" in str(e):
            print("Stack is already up to date.")
            return stack_name
        if "does not exist" in str(e):
            # Create if doesn't exist
            response = cfn.create_stack(
                StackName=stack_name,
                TemplateURL=template_url,
                Parameters=parameters,
                Capabilities=["CAPABILITY_NAMED_IAM"],
                OnFailure="ROLLBACK",
                Tags=[
                    {"Key": "ManagedBy", "Value": "Platform-CICD"},
                    {"Key": "Pipeline", "Value": SESSION_NAME},
                ],
            )
            print(f"Creating stack: {response['StackId']}")
            return response["StackId"]
        raise


def main():
    """Main pipeline execution."""
    print(f"Assuming role in target account: {TARGET_ACCOUNT_ID}")
    target_session = assume_cross_account_role(
        role_arn=DEPLOY_ROLE_ARN,
        session_name=SESSION_NAME,
    )
    
    # Verify identity
    sts = target_session.client("sts")
    identity = sts.get_caller_identity()
    print(f"Operating as: {identity['Arn']}")
    assert identity["Account"] == TARGET_ACCOUNT_ID
    
    # Deploy
    stack_id = deploy_stack(
        session=target_session,
        stack_name="platform-vpc-production",
        template_url="https://s3.amazonaws.com/templates-bucket/vpc.yaml",
        parameters=[
            {"ParameterKey": "Environment", "ParameterValue": "production"},
            {"ParameterKey": "VpcCidr", "ParameterValue": "10.1.0.0/16"},
        ],
    )
    print(f"Deployment initiated: {stack_id}")


if __name__ == "__main__":
    main()
```

### Trust Policy Conditions Table

| Condition Key | Purpose | Example Value | Use Case |
|--------------|---------|---------------|----------|
| `sts:ExternalId` | Prevents confused deputy attack | `"UniqueId-12345"` | Third-party vendors assuming roles in your account |
| `aws:PrincipalOrgID` | Restricts to AWS Organization | `"o-abc123def4"` | Any account in your org can assume (org-wide tools) |
| `aws:PrincipalOrgPaths` | Restricts to specific OU path | `"o-abc123/r-root/ou-prod/*"` | Only production OU accounts |
| `aws:MultiFactorAuthPresent` | Requires MFA | `"true"` | Human access requiring MFA step-up |
| `aws:SourceIp` | Restricts caller IP | `"10.0.0.0/8"` | Corporate network only |
| `aws:PrincipalTag/Department` | Tag-based access | `"platform-engineering"` | ABAC - attribute-based access |
| `sts:RoleSessionName` | Forces specific session name | `"${aws:username}"` | Audit trail - forces identifiable sessions |
| `aws:TokenIssueTime` | Time-based restriction | Recent timestamp | Short-lived access windows |

### Trust Policy with Multiple Conditions (Production-Grade)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCICDFromToolingAccount",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111111111111:role/GitHubActionsRole"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "aws:PrincipalOrgID": "o-abc123def4",
          "sts:ExternalId": "pipeline-deploy-prod-2024"
        },
        "IpAddress": {
          "aws:SourceIp": "10.0.0.0/8"
        }
      }
    },
    {
      "Sid": "AllowHumanBreakGlass",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111111111111:root"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "Bool": {
          "aws:MultiFactorAuthPresent": "true"
        },
        "StringEquals": {
          "aws:PrincipalOrgID": "o-abc123def4"
        },
        "StringLike": {
          "sts:RoleSessionName": "${aws:username}"
        }
      }
    }
  ]
}
```

### Role Chaining

Role chaining occurs when a principal assumes Role A, then uses those credentials to assume Role B.

```
User → AssumeRole(RoleA) → AssumeRole(RoleB) → AssumeRole(RoleC)
                                                        │
                                                        ▼
                                              Max session: 1 HOUR
                                              (cannot be extended)
```

**Key constraints:**
- Maximum session duration is capped at **1 hour** when role chaining (regardless of role's MaxSessionDuration)
- CloudTrail shows the full chain in `roleSessionName`
- Each hop requires its own trust policy + IAM policy pair
- AWS recommends max 2-3 hops for debuggability

### Common Patterns

| Pattern | Source | Target Role | Use Case |
|---------|--------|-------------|----------|
| Security Investigation | Security Account | `SecurityAuditRole` (ReadOnly) | IR team reads logs/resources in any account |
| Centralized CI/CD | Tooling Account | `PlatformDeployRole` (CloudFormation) | Pipeline deploys to dev/staging/prod |
| SSO/Human Access | Identity Account | `AdministratorAccess` / custom | Human operators via Permission Sets |
| Centralized Backup | Backup Account | `BackupExecutionRole` | AWS Backup copies snapshots cross-account |
| Config Aggregation | Audit Account | `ConfigReadRole` | AWS Config aggregator reads all accounts |


---

## 3. Mechanism 2: Resource Policies

### How Resource Policies Differ from Role Assumption

| Aspect | Role Assumption | Resource Policy |
|--------|----------------|-----------------|
| Identity context | Switches to target account role | Stays as source account principal |
| CloudTrail logging | Logged in BOTH accounts | Logged primarily in resource account |
| Permissions needed | Both sides (IAM + Trust) | Resource policy alone can suffice (for some services) |
| Credential management | Must manage temp creds | No credential exchange |
| KMS encryption | Seamless (you ARE target identity) | Requires explicit KMS cross-account grant |
| Complexity | Higher (STS call, session mgmt) | Lower (just call the resource) |
| Use case | Need to perform actions | Need to access a specific resource |

**Key insight**: With resource policies (for services that support them), the resource owner
can grant access and the caller does NOT need `sts:AssumeRole`. The caller just needs their
own IAM policy to allow the action on the resource ARN.

### Services Supporting Resource-Based Policies

| Service | Resource | Policy Field | Cross-Account Use Case |
|---------|----------|-------------|----------------------|
| S3 | Bucket | `BucketPolicy` | Shared data lake, log aggregation |
| KMS | Key | `KeyPolicy` | Shared encryption keys |
| SNS | Topic | `Policy` | Cross-account event notifications |
| SQS | Queue | `Policy` | Cross-account message processing |
| Lambda | Function | `Policy` | Cross-account invocation |
| ECR | Repository | `RepositoryPolicy` | Shared container images |
| Secrets Manager | Secret | `ResourcePolicy` | Shared secrets |
| EventBridge | Event Bus | `Policy` | Cross-account event routing |
| Glacier | Vault | `VaultAccessPolicy` | Shared archives |
| API Gateway | REST API | `Policy` | Cross-account API access |
| Backup | Vault | `AccessPolicy` | Cross-account backup copies |

### Example 1: Shared ECR Repository (Org-Wide Access)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrgPull",
      "Effect": "Allow",
      "Principal": "*",
      "Action": [
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage",
        "ecr:BatchCheckLayerAvailability"
      ],
      "Condition": {
        "StringEquals": {
          "aws:PrincipalOrgID": "o-abc123def4"
        }
      }
    },
    {
      "Sid": "AllowCICDPush",
      "Effect": "Allow",
      "Principal": {
        "AWS": [
          "arn:aws:iam::111111111111:role/CICDPipelineRole"
        ]
      },
      "Action": [
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage",
        "ecr:BatchCheckLayerAvailability",
        "ecr:PutImage",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload"
      ]
    }
  ]
}
```

### Example 2: Cross-Account KMS Key (Triple Requirement)

KMS is special - it requires THREE things for cross-account access:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                   KMS Cross-Account: Triple Permission                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  1. KEY POLICY (in key account):                                          │
│     Must explicitly allow the external account/principal                   │
│                                                                           │
│  2. IAM POLICY (in caller account):                                       │
│     Caller must have kms:Decrypt/Encrypt on the key ARN                   │
│                                                                           │
│  3. GRANT (optional alternative to #1 for specific operations):           │
│     Can use kms:CreateGrant for delegated access                          │
│                                                                           │
│  ALL applicable policies must allow. Unlike S3 where bucket policy        │
│  alone can grant cross-account access, KMS ALWAYS requires key policy +   │
│  caller IAM policy.                                                       │
│                                                                           │
└─────────────────────────────────────────────────────────────────────────┘
```

**KMS Key Policy (in account 222222222222):**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowLocalAdmin",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::222222222222:root"
      },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "AllowCrossAccountDecrypt",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111111111111:root"
      },
      "Action": [
        "kms:Decrypt",
        "kms:DescribeKey",
        "kms:GenerateDataKey*"
      ],
      "Resource": "*"
    }
  ]
}
```

**Caller IAM Policy (in account 111111111111):**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowKMSCrossAccount",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt",
        "kms:DescribeKey",
        "kms:GenerateDataKey*"
      ],
      "Resource": "arn:aws:kms:eu-west-1:222222222222:key/mrk-1234abcd"
    }
  ]
}
```

### Example 3: Cross-Account EventBridge Bus

**Event Bus Policy (in central account 333333333333):**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrgAccountsToPutEvents",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "events:PutEvents",
      "Resource": "arn:aws:events:eu-west-1:333333333333:event-bus/platform-events",
      "Condition": {
        "StringEquals": {
          "aws:PrincipalOrgID": "o-abc123def4"
        }
      }
    }
  ]
}
```

**Sending events from workload account (111111111111):**

```python
import boto3
import json

events = boto3.client("events", region_name="eu-west-1")

response = events.put_events(
    Entries=[
        {
            "Source": "com.company.orders",
            "DetailType": "OrderCreated",
            "Detail": json.dumps({
                "orderId": "ORD-12345",
                "customerId": "CUST-789",
                "amount": 99.99
            }),
            # Target the cross-account event bus
            "EventBusName": "arn:aws:events:eu-west-1:333333333333:event-bus/platform-events"
        }
    ]
)
```


---

## 4. Mechanism 3: RAM (Resource Access Manager)

### What RAM Does

RAM enables native AWS resource sharing without custom IAM policies or role assumption.
The shared resource appears as if it were local to the consuming account.

### How Sharing Works

```
┌───────────────────────────────────────────────────────────────────────────┐
│                        RAM Sharing Flow                                     │
├───────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  OWNER ACCOUNT                              PARTICIPANT ACCOUNT             │
│  (Network Account)                          (Workload Account)              │
│                                                                             │
│  1. Create Resource                                                         │
│     (e.g., Transit Gateway)                                                 │
│           │                                                                 │
│           ▼                                                                 │
│  2. Create RAM Resource Share              3a. (Org) Auto-accepted          │
│     - Specify resource ARN                     OR                           │
│     - Specify principals                   3b. (Non-org) Accept invitation  │
│       (account IDs or org/OU ARN)                │                          │
│           │                                      ▼                          │
│           └──────────────────────────►  4. Resource appears in              │
│                                            participant's console            │
│                                            (read as local resource)         │
│                                                  │                          │
│                                                  ▼                          │
│                                         5. Participant creates              │
│                                            associations/attachments         │
│                                            (e.g., TGW attachment)           │
│                                                                             │
└───────────────────────────────────────────────────────────────────────────┘
```

### Shareable Resources Table

| Service | Resource Type | What Participant Can Do | Common Use Case |
|---------|-------------|------------------------|-----------------|
| EC2 | Transit Gateway | Create attachments | Hub-and-spoke networking |
| EC2 | Subnets (VPC Sharing) | Launch instances, ENIs, ELBs | Shared VPC model |
| EC2 | Prefix Lists | Reference in security groups/routes | Centralized IP management |
| EC2 | Capacity Reservations | Launch into reserved capacity | Cost optimization |
| EC2 | Dedicated Hosts | Launch instances | License management |
| IPAM | Pools | Allocate CIDRs | Centralized IP address management |
| Route53 Resolver | Rules | Associate with VPCs | Centralized DNS resolution |
| Route53 Resolver | Query Log Configs | Associate with VPCs | Centralized DNS logging |
| Network Firewall | Firewall Policies | Reference in firewalls | Centralized firewall rules |
| Aurora | DB Clusters | Create clone | Cross-account DB cloning |
| AWS Outposts | Outpost | Launch resources | Shared edge infrastructure |
| License Manager | Configurations | Use licenses | Centralized license tracking |
| Resource Groups | Tag sync | Sync resource tags | Unified tagging |
| Systems Manager | Parameter Store | Read parameters | Shared configuration |
| CodeBuild | Projects/Report Groups | Execute builds | Shared CI infrastructure |
| Image Builder | Images/Components | Build/use images | Standardized AMIs |
| Glue | Databases/Tables | Query data | Data mesh/data lake |

### Org Sharing vs. Account-Level Sharing

| Aspect | Organization Sharing | Account-Level Sharing |
|--------|---------------------|----------------------|
| Principal | Organization ID or OU ARN | Individual account ID |
| Acceptance | **Auto-accepted** (no action needed) | Must accept invitation |
| Scope | All current and future accounts in scope | Specific account only |
| Prerequisite | RAM org sharing enabled in management account | None |
| Best for | Platform-wide resources (TGW, DNS) | Targeted sharing (specific partner) |

**Enable org sharing (required once from management account):**
```bash
aws ram enable-sharing-with-aws-organization
```

### Terraform Example: Transit Gateway Sharing and Consuming

**Owner account (Network Account) - shares TGW:**

```hcl
# --- Network Account (Owner) ---

resource "aws_ec2_transit_gateway" "platform" {
  description                     = "Platform Transit Gateway"
  default_route_table_association = "disable"
  default_route_table_propagation = "disable"
  auto_accept_shared_attachments  = "enable"

  tags = {
    Name      = "platform-tgw"
    ManagedBy = "platform-networking"
  }
}

# RAM Resource Share - share TGW with entire organization
resource "aws_ram_resource_share" "tgw_share" {
  name                      = "platform-tgw-share"
  allow_external_principals = false  # Org-only

  tags = {
    Name = "platform-tgw-share"
  }
}

# Associate the TGW with the RAM share
resource "aws_ram_resource_association" "tgw" {
  resource_arn       = aws_ec2_transit_gateway.platform.arn
  resource_share_arn = aws_ram_resource_share.tgw_share.arn
}

# Share with the entire organization
resource "aws_ram_principal_association" "org" {
  principal          = "arn:aws:organizations::111111111111:organization/o-abc123def4"
  resource_share_arn = aws_ram_resource_share.tgw_share.arn
}

# Alternatively, share with specific OU only:
# resource "aws_ram_principal_association" "workload_ou" {
#   principal          = "arn:aws:organizations::111111111111:ou/o-abc123def4/ou-root-workloads"
#   resource_share_arn = aws_ram_resource_share.tgw_share.arn
# }

# Route tables for different traffic types
resource "aws_ec2_transit_gateway_route_table" "shared_services" {
  transit_gateway_id = aws_ec2_transit_gateway.platform.id
  tags = { Name = "tgw-rt-shared-services" }
}

resource "aws_ec2_transit_gateway_route_table" "isolated" {
  transit_gateway_id = aws_ec2_transit_gateway.platform.id
  tags = { Name = "tgw-rt-isolated-workloads" }
}
```

**Participant account (Workload Account) - consumes shared TGW:**

```hcl
# --- Workload Account (Participant) ---

# Look up the shared Transit Gateway (appears local after RAM share)
data "aws_ec2_transit_gateway" "shared" {
  filter {
    name   = "tag:Name"
    values = ["platform-tgw"]
  }

  filter {
    name   = "state"
    values = ["available"]
  }
}

# Create VPC
resource "aws_vpc" "workload" {
  cidr_block           = "10.42.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name = "workload-vpc"
  }
}

resource "aws_subnet" "tgw_attachment" {
  count             = 2
  vpc_id            = aws_vpc.workload.id
  cidr_block        = cidrsubnet("10.42.252.0/24", 1, count.index)
  availability_zone = data.aws_availability_zones.available.names[count.index]

  tags = {
    Name = "tgw-attachment-${count.index}"
  }
}

# Attach workload VPC to the shared Transit Gateway
resource "aws_ec2_transit_gateway_vpc_attachment" "workload" {
  subnet_ids         = aws_subnet.tgw_attachment[*].id
  transit_gateway_id = data.aws_ec2_transit_gateway.shared.id
  vpc_id             = aws_vpc.workload.id

  transit_gateway_default_route_table_association = false
  transit_gateway_default_route_table_propagation = false

  tags = {
    Name = "workload-tgw-attachment"
  }
}

# Route traffic to other accounts via TGW
resource "aws_route" "to_shared_services" {
  route_table_id         = aws_vpc.workload.main_route_table_id
  destination_cidr_block = "10.0.0.0/8"  # All internal
  transit_gateway_id     = data.aws_ec2_transit_gateway.shared.id
}
```


---

## 5. VPC Sharing (Advanced RAM)

### How It Works

VPC Sharing allows a VPC owner to share subnets with other accounts in the same organization.
Participants can launch their own resources into the shared subnets but cannot modify the
networking infrastructure.

```
┌────────────────────────────────────────────────────────────────────────────┐
│                         VPC Sharing Model                                    │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  OWNER ACCOUNT (Network Team)                                                │
│  ┌────────────────────────────────────────────────────────────────────┐     │
│  │  VPC: 10.0.0.0/16                                                  │     │
│  │  ┌──────────────────┐  ┌──────────────────┐  ┌────────────────┐   │     │
│  │  │ Subnet-A (shared)│  │ Subnet-B (shared)│  │ Subnet-C (own) │   │     │
│  │  │ 10.0.1.0/24      │  │ 10.0.2.0/24      │  │ 10.0.3.0/24    │   │     │
│  │  │                  │  │                  │  │                │   │     │
│  │  │  ┌────┐ ┌────┐  │  │  ┌────┐ ┌────┐  │  │  ┌────┐       │   │     │
│  │  │  │EC2 │ │EC2 │  │  │  │ECS │ │RDS │  │  │  │NAT │       │   │     │
│  │  │  │Acct│ │Acct│  │  │  │Acct│ │Acct│  │  │  │GW  │       │   │     │
│  │  │  │ A  │ │ B  │  │  │  │ A  │ │ B  │  │  │  │    │       │   │     │
│  │  │  └────┘ └────┘  │  │  └────┘ └────┘  │  │  └────┘       │   │     │
│  │  └──────────────────┘  └──────────────────┘  └────────────────┘   │     │
│  │                                                                    │     │
│  │  Owner manages: VPC, Subnets, Route Tables, NACLs, IGW, NAT, TGW  │     │
│  └────────────────────────────────────────────────────────────────────┘     │
│                                                                              │
│  PARTICIPANT ACCOUNTS                                                        │
│  - Launch EC2, RDS, ECS, Lambda, ELB into shared subnets                     │
│  - Manage their own Security Groups                                          │
│  - Cannot see or modify networking infrastructure                            │
│                                                                              │
└────────────────────────────────────────────────────────────────────────────┘
```

### When to Use VPC Sharing vs. Separate VPCs

| Criteria | VPC Sharing | Separate VPCs |
|----------|-------------|---------------|
| IP address conservation | Excellent - single VPC CIDR | Each VPC needs its own CIDR |
| Network isolation | Logical (Security Groups) | Physical (separate VPCs) |
| Compliance requirements | Shared network layer | Full network isolation |
| Cost | Lower (fewer NAT GWs, endpoints) | Higher (duplicate infrastructure) |
| Operational model | Central network team controls | Each team self-service |
| Blast radius | Larger (shared routing) | Smaller (isolated routing) |
| Latency between workloads | Zero (same VPC) | Requires peering/TGW |
| Best for | Dev/test, cost-sensitive, low-risk | Production, regulated, PCI/HIPAA |

### What Participants CAN and CANNOT Do

| Action | Owner | Participant |
|--------|-------|-------------|
| Create/delete VPC | ✅ | ❌ |
| Create/delete subnets | ✅ | ❌ |
| Modify route tables | ✅ | ❌ |
| Modify NACLs | ✅ | ❌ |
| Create/manage Internet Gateway | ✅ | ❌ |
| Create/manage NAT Gateway | ✅ | ❌ |
| Create/manage VPC Endpoints | ✅ | ❌ |
| Create/manage Transit Gateway attachments | ✅ | ❌ |
| View VPC/subnet details | ✅ | ✅ (limited) |
| Launch EC2 instances | ✅ | ✅ |
| Create/manage Security Groups | ✅ | ✅ (own resources only) |
| Create/manage ENIs | ✅ | ✅ |
| Launch RDS instances | ✅ | ✅ |
| Create ALB/NLB | ✅ | ✅ |
| Create ECS tasks | ✅ | ✅ |
| Create Lambda (VPC-attached) | ✅ | ✅ |
| Create VPC Peering | ✅ | ❌ |
| Create Flow Logs | ✅ | ✅ (own ENIs) |
| Reference other participant's SGs | ✅ | ❌ (cannot cross-reference) |

### Terraform Example: VPC Sharing

**Owner account - shares subnets:**

```hcl
# --- Owner Account (Network) ---

resource "aws_vpc" "shared" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name        = "shared-vpc"
    Environment = "shared"
  }
}

resource "aws_subnet" "app_tier" {
  count             = 3
  vpc_id            = aws_vpc.shared.id
  cidr_block        = cidrsubnet("10.0.0.0/16", 8, count.index + 10)
  availability_zone = data.aws_availability_zones.available.names[count.index]

  tags = {
    Name = "shared-app-tier-${count.index}"
    Tier = "application"
  }
}

resource "aws_subnet" "data_tier" {
  count             = 3
  vpc_id            = aws_vpc.shared.id
  cidr_block        = cidrsubnet("10.0.0.0/16", 8, count.index + 20)
  availability_zone = data.aws_availability_zones.available.names[count.index]

  tags = {
    Name = "shared-data-tier-${count.index}"
    Tier = "data"
  }
}

# RAM share for app-tier subnets to App Team OU
resource "aws_ram_resource_share" "app_subnets" {
  name                      = "shared-app-subnets"
  allow_external_principals = false
}

resource "aws_ram_resource_association" "app_subnets" {
  count              = 3
  resource_arn       = aws_subnet.app_tier[count.index].arn
  resource_share_arn = aws_ram_resource_share.app_subnets.arn
}

resource "aws_ram_principal_association" "app_team_ou" {
  principal          = "arn:aws:organizations::111111111111:ou/o-abc123def4/ou-root-appteams"
  resource_share_arn = aws_ram_resource_share.app_subnets.arn
}

# RAM share for data-tier subnets to Data Team OU
resource "aws_ram_resource_share" "data_subnets" {
  name                      = "shared-data-subnets"
  allow_external_principals = false
}

resource "aws_ram_resource_association" "data_subnets" {
  count              = 3
  resource_arn       = aws_subnet.data_tier[count.index].arn
  resource_share_arn = aws_ram_resource_share.data_subnets.arn
}

resource "aws_ram_principal_association" "data_team_ou" {
  principal          = "arn:aws:organizations::111111111111:ou/o-abc123def4/ou-root-datateams"
  resource_share_arn = aws_ram_resource_share.data_subnets.arn
}
```

**Participant account - uses shared subnets:**

```hcl
# --- Participant Account (App Team) ---

# Shared subnets appear in the participant account automatically
data "aws_subnets" "shared_app" {
  filter {
    name   = "tag:Tier"
    values = ["application"]
  }

  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.shared.id]
  }
}

data "aws_vpc" "shared" {
  filter {
    name   = "tag:Name"
    values = ["shared-vpc"]
  }
}

# Participant creates their own security group
resource "aws_security_group" "app" {
  name_prefix = "app-"
  description = "Application security group"
  vpc_id      = data.aws_vpc.shared.id

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/16"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "app-sg"
  }
}

# Launch resources into the shared subnet
resource "aws_instance" "app" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = "t3.medium"
  subnet_id              = data.aws_subnets.shared_app.ids[0]
  vpc_security_group_ids = [aws_security_group.app.id]

  tags = {
    Name = "app-server"
  }
}

# ALB in shared subnets
resource "aws_lb" "app" {
  name               = "app-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.app.id]
  subnets            = data.aws_subnets.shared_app.ids

  tags = {
    Name = "app-alb"
  }
}
```


---

## 6. How All Three Work Together

### Enterprise Architecture: Mechanism Assignment

```
┌────────────────────────────────────────────────────────────────────────────────┐
│                    ENTERPRISE MULTI-ACCOUNT ARCHITECTURE                         │
│                    Mechanism Used for Each Connection                            │
├────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌─────────────┐        ┌─────────────┐        ┌─────────────┐                 │
│  │  MANAGEMENT │        │  SECURITY   │        │   LOGGING   │                 │
│  │  ACCOUNT    │        │  ACCOUNT    │        │   ACCOUNT   │                 │
│  │             │        │             │        │             │                 │
│  │ Org mgmt   │        │ GuardDuty   │        │ CloudTrail  │                 │
│  │ SSO        │        │ SecurityHub │        │ Config      │                 │
│  └──────┬──────┘        └──────┬──────┘        └──────┬──────┘                 │
│         │                      │                      │                         │
│    [ROLE ASSUMPTION]     [ROLE ASSUMPTION]     [RESOURCE POLICY]                │
│    SSO Permission Sets   Investigate any acct   S3 bucket policy                │
│         │                      │                allows org-wide                  │
│         │                      │                log delivery                     │
│         │                      │                      │                         │
│  ┌──────┴──────────────────────┴──────────────────────┴──────┐                 │
│  │                      NETWORK ACCOUNT                       │                 │
│  │                                                            │                 │
│  │  Transit Gateway ────────── [RAM] ──────── shared to org   │                 │
│  │  Shared VPC Subnets ─────── [RAM] ──────── shared to OUs  │                 │
│  │  Route53 Resolver Rules ─── [RAM] ──────── shared to org   │                 │
│  │  IPAM Pools ─────────────── [RAM] ──────── shared to org   │                 │
│  │                                                            │                 │
│  └────────────────────────────────────────────────────────────┘                 │
│         │                                                                        │
│    [RAM - TGW attach]                                                            │
│         │                                                                        │
│  ┌──────┴───────────────────────────────────────────────────────────────┐       │
│  │                        WORKLOAD ACCOUNTS                              │       │
│  │                                                                       │       │
│  │  ┌───────────────┐   ┌───────────────┐   ┌───────────────┐          │       │
│  │  │  PROD ACCT A  │   │  PROD ACCT B  │   │  PROD ACCT C  │          │       │
│  │  │               │   │               │   │               │          │       │
│  │  │ [ROLE ASSUME] │   │ [ROLE ASSUME] │   │ [RES POLICY]  │          │       │
│  │  │ CI/CD deploys │   │ CI/CD deploys │   │ S3 data share │          │       │
│  │  │ from Tooling  │   │ from Tooling  │   │ to Data Lake  │          │       │
│  │  │               │   │               │   │               │          │       │
│  │  │ [RES POLICY]  │   │ [RES POLICY]  │   │ [RES POLICY]  │          │       │
│  │  │ ECR pull from │   │ KMS decrypt   │   │ EventBridge   │          │       │
│  │  │ Shared Acct   │   │ shared key    │   │ to central bus│          │       │
│  │  └───────────────┘   └───────────────┘   └───────────────┘          │       │
│  │                                                                       │       │
│  └───────────────────────────────────────────────────────────────────────┘       │
│                                                                                  │
│  ┌───────────────────────────────────────────────────┐                          │
│  │              TOOLING ACCOUNT                       │                          │
│  │                                                   │                          │
│  │  CI/CD Pipeline ──[ROLE ASSUMPTION]──► All accts  │                          │
│  │  Shared ECR ──────[RESOURCE POLICY]──► Org pull   │                          │
│  │  Artifact S3 ─────[RESOURCE POLICY]──► Org read   │                          │
│  │                                                   │                          │
│  └───────────────────────────────────────────────────┘                          │
│                                                                                  │
└────────────────────────────────────────────────────────────────────────────────┘

LEGEND:
  [RAM]              = AWS Resource Access Manager (native sharing)
  [ROLE ASSUMPTION]  = STS AssumeRole (identity switches)
  [RESOURCE POLICY]  = Resource-based policy (identity stays)
```

### Decision Framework Flowchart

```
                        ┌─────────────────────────┐
                        │ Need cross-account       │
                        │ access to a resource?    │
                        └────────────┬────────────┘
                                     │
                                     ▼
                        ┌─────────────────────────┐
                        │ Does the resource type   │     YES
                        │ support RAM sharing?     ├──────────────┐
                        │ (TGW, Subnet, IPAM,     │              │
                        │  Resolver, Aurora...)    │              ▼
                        └────────────┬────────────┘    ┌──────────────────┐
                                     │ NO              │ Use RAM           │
                                     ▼                 │ - Simplest        │
                        ┌─────────────────────────┐    │ - No policy mgmt  │
                        │ Do you need to perform   │    │ - Resource local  │
                        │ ACTIONS in the other     │    └──────────────────┘
                        │ account (e.g., deploy,   │
                        │ create resources, run    │     YES
                        │ commands)?               ├──────────────┐
                        └────────────┬────────────┘              │
                                     │ NO                        ▼
                                     ▼                 ┌──────────────────┐
                        ┌─────────────────────────┐    │ Use Role          │
                        │ Does the resource        │    │ Assumption        │
                        │ support resource-based   │    │ - Full control    │
                        │ policies?                │    │ - Temp creds      │
                        │ (S3, KMS, SQS, SNS,     │    │ - Identity switch │
                        │  Lambda, ECR, EB...)     │    └──────────────────┘
                        └────────────┬────────────┘
                              │             │
                             YES            NO
                              │             │
                              ▼             ▼
                   ┌────────────────┐  ┌────────────────┐
                   │ Use Resource   │  │ Use Role       │
                   │ Policy         │  │ Assumption     │
                   │ - Keep own ID  │  │ (fallback)     │
                   │ - Simpler      │  │                │
                   │ - No STS call  │  │                │
                   └────────────────┘  └────────────────┘
```

---

## 7. Security Considerations

### The Confused Deputy Problem

```
WITHOUT ExternalId (VULNERABLE):
┌──────────────┐                    ┌──────────────┐
│ Your Account │  Trust policy:     │ Third-Party  │
│              │  "Allow 3rd party  │ Service      │
│  IAM Role ◄──┤   account to      │              │
│  (has S3     │   assume"         │  Legitimate  │
│   access)    │                    │  Customer    │
└──────────────┘                    └──────────────┘
       ▲
       │ ALSO assumes your role!
       │ (same 3rd party account)
┌──────┴───────┐
│ Malicious    │  The malicious actor tells the third-party
│ Actor (also  │  service to assume YOUR role (since they know
│ customer of  │  the role ARN) and access YOUR S3 data.
│ 3rd party)   │
└──────────────┘

WITH ExternalId (PROTECTED):
┌──────────────┐                    ┌──────────────┐
│ Your Account │  Trust policy:     │ Third-Party  │
│              │  "Allow 3rd party  │ Service      │
│  IAM Role    │   IF ExternalId =  │              │
│              │   'SECRET-XYZ'"    │  Knows your  │
│              │                    │  ExternalId  │
└──────────────┘                    └──────────────┘
       ▲
       │ BLOCKED! Does not know ExternalId
       │
┌──────┴───────┐
│ Malicious    │  Cannot provide the correct ExternalId
│ Actor        │  → AssumeRole DENIED
└──────────────┘
```

**ExternalId trust policy:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::999999999999:root"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "sts:ExternalId": "customer-unique-id-8f4k2m"
        }
      }
    }
  ]
}
```

### Audit and Detection

| Tool | What It Detects | Configuration |
|------|----------------|---------------|
| **CloudTrail** | `AssumeRole` events (who assumed what, when, from where) | Org trail enabled |
| **IAM Access Analyzer** | Resources shared externally (S3, KMS, SQS, IAM roles) | Org-level analyzer |
| **AWS Config** | `iam-role-cross-account-trust` rule flags overly permissive trusts | Org-wide Config |
| **GuardDuty** | Unusual cross-account activity patterns | Delegated admin |
| **SCPs** | Prevent creation of roles trusting external accounts | Applied to OUs |

**Config rule for detecting broadly trusted roles:**
```json
{
  "ConfigRuleName": "iam-cross-account-trust-check",
  "Source": {
    "Owner": "AWS",
    "SourceIdentifier": "IAM_ROLE_MANAGED_POLICY_CHECK"
  },
  "InputParameters": {}
}
```

**SCP preventing external trust (applied to workload OUs):**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyExternalRoleTrust",
      "Effect": "Deny",
      "Action": [
        "iam:CreateRole",
        "iam:UpdateAssumeRolePolicy"
      ],
      "Resource": "*",
      "Condition": {
        "ForAnyValue:StringNotLike": {
          "iam:PermissionsBoundary": "arn:aws:iam::*:policy/PlatformPermissionBoundary"
        }
      }
    }
  ]
}
```

**Better SCP - deny trusting accounts outside the org:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyExternalTrustCreation",
      "Effect": "Deny",
      "Action": [
        "iam:CreateRole",
        "iam:UpdateAssumeRolePolicy"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:PrincipalOrgID": "o-abc123def4"
        },
        "Bool": {
          "aws:PrincipalIsAWSService": "false"
        }
      }
    }
  ]
}
```

### Least Privilege Progression

| Level | Trust Policy Principal | Security | Use Case |
|-------|----------------------|----------|----------|
| 1 (Weakest) | `"AWS": "arn:aws:iam::111111111111:root"` | Any principal in the account can assume | Never in production |
| 2 | `"AWS": "arn:aws:iam::111111111111:role/SpecificRole"` | Only that specific role | Standard cross-account |
| 3 | Specific role + `aws:PrincipalOrgID` condition | Role must also be in org | Defense in depth |
| 4 | Specific role + OrgID + `sts:ExternalId` | Triple validation | Third-party access |
| 5 | Specific role + OrgID + `aws:SourceIp` + MFA | Maximum restriction | Break-glass human access |


---

## 8. Architecture Decisions Table

| Scenario | Option A | Option B | Recommendation | Why |
|----------|----------|----------|----------------|-----|
| **S3 data sharing** | Bucket policy (resource-based) | AssumeRole into data account | **Bucket policy** for read-only; **AssumeRole** if write/manage | Bucket policy is simpler, caller keeps identity for CloudTrail attribution |
| **CI/CD deployment** | Per-account deployment roles (AssumeRole) | Single shared role | **Per-account roles** with identical permissions | Blast radius isolation; if one role is compromised, others unaffected |
| **Networking connectivity** | VPC Peering | RAM-shared Transit Gateway | **RAM + TGW** at scale (>3 VPCs) | Peering is O(n^2); TGW is O(n); RAM makes TGW available without extra IAM |
| **Human access** | IAM users per account | SSO with Permission Sets (AssumeRole) | **SSO/IAM Identity Center** | Centralized; temporary credentials; no long-lived keys; audit trail |
| **Org-wide resource access** | List all account IDs in policy | Use `aws:PrincipalOrgID` condition | **PrincipalOrgID** | Future-proof; new accounts auto-included; no policy updates needed |
| **Container images** | ECR per account + replication | Shared ECR with resource policy | **Shared ECR + resource policy** for base images; per-account for app images | Base images shared org-wide; app images isolated per workload |
| **Encryption keys** | Per-account KMS keys | Shared KMS key with cross-account policy | **Per-account keys** for isolation; **shared key** for shared data | Shared keys create coupling; per-account keys isolate blast radius |
| **DNS resolution** | Route53 per account | RAM-shared Resolver rules | **RAM-shared Resolver rules** | Single source of truth; no drift; automatic for new accounts |
| **Secrets sharing** | Cross-account Secrets Manager policy | Parameter Store + RAM | **Secrets Manager resource policy** for sensitive data | Native rotation, audit, fine-grained access |
| **Event routing** | Direct SNS cross-account | EventBridge cross-account bus | **EventBridge** for complex routing; **SNS** for simple fan-out | EventBridge has rules, filtering, schema; SNS for raw pub/sub |

### Decision Matrix: Mechanism Selection by Access Pattern

| Access Pattern | Mechanism | Example |
|---------------|-----------|---------|
| Deploy infrastructure in another account | Role Assumption | CI/CD pipeline deploying CFN stacks |
| Read data from another account's S3 | Resource Policy | Analytics reading production data |
| Share networking infrastructure | RAM | Transit Gateway, subnets, IPAM pools |
| Investigate security incident in any account | Role Assumption | Security team break-glass access |
| Send events to central bus | Resource Policy | Workload events to platform bus |
| Share container images org-wide | Resource Policy | ECR repository policy with PrincipalOrgID |
| Provide DNS resolution to all accounts | RAM | Route53 Resolver rules shared to org |
| Allow third-party monitoring tool access | Role Assumption + ExternalId | Datadog, New Relic reading metrics |
| Share IP address management | RAM | IPAM pools to workload OUs |
| Cross-account database clone | RAM | Aurora cluster sharing |

---

## 9. Interview-Ready Talking Points

### 5 Crisp Statements

1. **"Cross-account access requires a two-sided permission model: the caller must have permission to assume, AND the target must trust the caller. I design both sides with least-privilege conditions including PrincipalOrgID and ExternalId for defense in depth."**

2. **"I use three mechanisms based on the access pattern: RAM for native sharing of networking and infrastructure resources, resource policies for data-plane access where the caller retains its identity, and role assumption for control-plane operations where the caller needs to act AS the target account."**

3. **"For enterprise CI/CD, I deploy per-account IAM roles with identical permission boundaries, assumed by a pipeline role in the tooling account. This gives blast radius isolation - compromising one deployment role doesn't affect other accounts - while maintaining a single pipeline codebase."**

4. **"VPC sharing via RAM is my go-to for non-production environments where IP conservation and cost matter more than hard network isolation. For production and regulated workloads, I use separate VPCs connected through a RAM-shared Transit Gateway with segmented route tables."**

5. **"I prevent confused deputy attacks with ExternalId conditions, detect overly broad trust relationships using IAM Access Analyzer and AWS Config rules, and enforce organizational boundaries through SCPs that deny role trust creation for principals outside the organization."**

### Bonus Talking Points

- **On RAM vs. Resource Policies**: "RAM is the right answer when the service supports it because it eliminates policy management entirely - the resource just appears local. Resource policies are for services where you need fine-grained conditional access without identity switching."

- **On Role Chaining**: "I'm careful about role chaining because it caps session duration at 1 hour regardless of the role's configured maximum. For long-running processes, I assume directly from a service-linked role rather than chaining through intermediate hops."

- **On Audit**: "Every AssumeRole call appears in CloudTrail in both the calling and target account. I use IAM Access Analyzer at the organization level to continuously identify resources that are accessible from outside the organization - this catches policy drift immediately."

---

## 10. References

| Topic | Link |
|-------|------|
| IAM Cross-Account Tutorial | https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_cross-account-with-roles.html |
| Confused Deputy Problem | https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html |
| RAM User Guide | https://docs.aws.amazon.com/ram/latest/userguide/what-is.html |
| RAM Shareable Resources | https://docs.aws.amazon.com/ram/latest/userguide/shareable.html |
| VPC Sharing | https://docs.aws.amazon.com/vpc/latest/userguide/vpc-sharing.html |
| S3 Cross-Account Access | https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-walkthroughs-managing-access-example2.html |
| KMS Cross-Account Access | https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying-external-accounts.html |
| IAM Access Analyzer | https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html |
| STS AssumeRole API | https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html |
| EventBridge Cross-Account | https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-cross-account.html |
| SCPs | https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html |
| IAM Policy Evaluation (Cross-Account) | https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic-cross-account.html |
| AWS Organizations Conditions | https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-principalorgid |
| Transit Gateway RAM Sharing | https://docs.aws.amazon.com/vpc/latest/tgw/tgw-share.html |

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────────┐
│              CROSS-ACCOUNT ACCESS CHEAT SHEET                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  RAM:          Resource appears local. No policies needed.        │
│                Best for: TGW, Subnets, IPAM, Resolver, Aurora     │
│                                                                   │
│  Resource      Caller keeps own identity. Policy on resource.     │
│  Policy:       Best for: S3, KMS, SQS, SNS, ECR, EventBridge     │
│                                                                   │
│  Role          Caller becomes target identity. STS temp creds.    │
│  Assumption:   Best for: CI/CD, human access, cross-acct actions  │
│                                                                   │
├─────────────────────────────────────────────────────────────────┤
│  SECURITY CHECKLIST:                                              │
│  [ ] PrincipalOrgID on all cross-account trust policies           │
│  [ ] ExternalId for third-party access                            │
│  [ ] IAM Access Analyzer enabled at org level                     │
│  [ ] SCP preventing external trust in workload OUs                │
│  [ ] CloudTrail org trail capturing AssumeRole events             │
│  [ ] Config rule detecting broad trust policies                   │
│  [ ] Permission boundaries on workload account roles              │
│  [ ] Session tags for attribution in shared roles                 │
└─────────────────────────────────────────────────────────────────┘
```
