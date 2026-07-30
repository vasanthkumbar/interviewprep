# Security Account Accessing 1000 Accounts

## The Pattern

```
Security Account (ONE)                    1000 Workload Accounts
┌─────────────────────────┐              ┌─────────────────────────────┐
│                         │              │ Account 1: SecurityAuditRole │
│  Security Analyst       │──AssumeRole──→│ Account 2: SecurityAuditRole │
│  or Lambda automation   │              │ ...                          │
│                         │              │ Account 1000: SecurityAuditRole│
└─────────────────────────┘              └─────────────────────────────┘
```

## How It Works

1. **ONE role definition** (same name, same trust) deployed to ALL 1000 accounts
2. **ONE IAM policy** in security account allowing assume to all

---

## Step 1: Deploy Same Role to All Accounts (StackSets)

```yaml
# CloudFormation template - deployed via StackSet to all accounts
Resources:
  SecurityAuditRole:
    Type: AWS::IAM::Role
    Properties:
      RoleName: SecurityAuditRole
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              AWS: "arn:aws:iam::SECURITY_ACCOUNT_ID:root"
            Action: "sts:AssumeRole"
            Condition:
              StringEquals:
                aws:PrincipalOrgID: "o-abc123def"
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/SecurityAudit
        - arn:aws:iam::aws:policy/ReadOnlyAccess
```

Deploy to all:
```bash
aws cloudformation create-stack-set \
  --stack-set-name security-audit-roles \
  --template-body file://security-audit-role.yaml \
  --permission-model SERVICE_MANAGED \
  --auto-deployment Enabled=true,RetainStacksOnAccountRemoval=false

aws cloudformation create-stack-instances \
  --stack-set-name security-audit-roles \
  --deployment-targets OrganizationalUnitIds=["r-root"] \
  --regions ["us-east-1"]
```

`SERVICE_MANAGED` + `r-root` = deploys to every account, auto-deploys to new ones.

## Step 2: IAM Policy in Security Account

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::*:role/SecurityAuditRole"
    }
  ]
}
```

The `*` in account ID means "any account". Safe because the TARGET role's trust policy has PrincipalOrgID condition.

## Step 3: Automation (Lambda Scanning All 1000 Accounts)

```python
import boto3

org_client = boto3.client('organizations')
sts_client = boto3.client('sts')

# Get all accounts
accounts = []
paginator = org_client.get_paginator('list_accounts')
for page in paginator.paginate():
    accounts.extend(page['Accounts'])

# Scan each account
for account in accounts:
    account_id = account['Id']
    
    response = sts_client.assume_role(
        RoleArn=f'arn:aws:iam::{account_id}:role/SecurityAuditRole',
        RoleSessionName=f'security-scan-{account_id}'
    )
    
    creds = response['Credentials']
    
    guardduty = boto3.client(
        'guardduty',
        aws_access_key_id=creds['AccessKeyId'],
        aws_secret_access_key=creds['SecretAccessKey'],
        aws_session_token=creds['SessionToken']
    )
    
    detectors = guardduty.list_detectors()['DetectorIds']
    for detector_id in detectors:
        findings = guardduty.list_findings(
            DetectorId=detector_id,
            FindingCriteria={'Criterion': {'severity': {'Gte': 7}}}
        )
        if findings['FindingIds']:
            print(f"ALERT: Account {account_id} has critical findings")
```

## The Full Picture

```
┌─────────────────────────────────────────────────────────────────┐
│ Security Account                                                 │
│                                                                   │
│ ┌───────────────────┐  ┌───────────────────────────────────┐   │
│ │ SecurityTeamRole   │  │ AutomationRole (Lambda)            │   │
│ │ Policy: Allow      │  │ Policy: Allow AssumeRole           │   │
│ │ AssumeRole on      │  │ on *:role/SecurityAuditRole        │   │
│ │ *:SecurityAuditRole│  │                                   │   │
│ └───────────────────┘  └───────────────────────────────────┘   │
└──────────────────────────────┬──────────────────────────────────┘
                               │ sts:AssumeRole (one at a time)
        ┌──────────────────────┼──────────────────────────┐
        ▼                      ▼                          ▼
┌──────────────┐    ┌──────────────┐           ┌──────────────┐
│ Account 1    │    │ Account 2    │    ...    │ Account 1000 │
│ SecurityAudit│    │ SecurityAudit│           │ SecurityAudit│
│ Role         │    │ Role         │           │ Role         │
│ (ReadOnly)   │    │ (ReadOnly)   │           │ (ReadOnly)   │
│ Trust: SecAcct│   │ Trust: SecAcct│          │ Trust: SecAcct│
│ + OrgID      │    │ + OrgID      │           │ + OrgID      │
└──────────────┘    └──────────────┘           └──────────────┘

All deployed by ONE StackSet.
```

## Terraform Alternative (No StackSets)

### Option A: Wrapper script (loops through accounts)

```bash
#!/bin/bash
ACCOUNTS=$(aws organizations list-accounts --query 'Accounts[?Status==`ACTIVE`].Id' --output text)

for ACCOUNT_ID in $ACCOUNTS; do
  terraform apply -auto-approve \
    -var="target_account_id=$ACCOUNT_ID" \
    -var="security_account_id=999999999999"
done
```

### Option B: Terragrunt (cleanest at scale)

```bash
terragrunt run-all apply  # parallel execution across all accounts
```

### Option C: AFT Global Customizations (automatic)

```hcl
# aft-global-customizations/terraform/main.tf
# Runs in EVERY account automatically

resource "aws_iam_role" "security_audit" {
  name = "SecurityAuditRole"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { AWS = "arn:aws:iam::999999999999:root" }
      Action    = "sts:AssumeRole"
      Condition = { StringEquals = { "aws:PrincipalOrgID" = "o-abc123def" } }
    }]
  })
  managed_policy_arns = [
    "arn:aws:iam::aws:policy/SecurityAudit",
    "arn:aws:iam::aws:policy/ReadOnlyAccess"
  ]
}
```

## Comparison

| Approach | Scales? | Effort | Best For |
|----------|---------|--------|----------|
| StackSets (CloudFormation) | ✅ Auto | Low | CFN-native orgs |
| Wrapper script + Terraform | ✅ Manual trigger | Medium | Custom pipelines |
| Terragrunt | ✅ Parallel | Low-Medium | Terraform-heavy orgs |
| AFT global customizations | ✅ Auto | Low | Orgs using AFT |
