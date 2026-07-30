# How Role Assumption Works Cross-Account

## The Flow (Step by Step)

```
Account A (Source: 111111111111)          Account B (Target: 222222222222)
┌─────────────────────────────┐          ┌─────────────────────────────────┐
│                             │          │                                 │
│  PipelineRole               │          │  DeploymentRole                 │
│  (wants to deploy in B)     │          │  (allows A to assume it)        │
│                             │          │                                 │
│  IAM Policy:                │          │  Trust Policy:                  │
│  "Allow sts:AssumeRole      │  ──→     │  "Allow 111111111111            │
│   on DeploymentRole in B"   │  STS     │   to assume this role"          │
│                             │  call    │                                 │
│                             │  ←──     │  Returns: temporary credentials │
│                             │          │  (AccessKey + Secret + Token)   │
└─────────────────────────────┘          └─────────────────────────────────┘
```

## Two Sides Must Agree

```
Side 1 (Caller's IAM policy in Account A):
  "Yes, I'm allowed to CALL sts:AssumeRole on that role"

Side 2 (Role's trust policy in Account B):
  "Yes, I TRUST that caller to assume me"

If either side says no → Access Denied
```

## What Happens Under the Hood

```
Step 1: Caller in Account A calls AWS STS
        "Give me temporary credentials for role X in Account B"
                    │
                    ▼
Step 2: STS checks:
        ├── Does caller have sts:AssumeRole permission? (IAM policy)
        ├── Does target role trust this caller? (trust policy)
        ├── Are conditions met? (ExternalId, MFA, OrgID, etc.)
        │
        ├── ALL YES → issue temporary credentials
        └── ANY NO → Access Denied
                    │
                    ▼
Step 3: STS returns:
        ├── AccessKeyId (temporary)
        ├── SecretAccessKey (temporary)
        ├── SessionToken (temporary)
        └── Expiration (default 1 hour, max 12 hours)
                    │
                    ▼
Step 4: Caller uses these temp credentials to make API calls
        → AWS sees these calls as coming FROM Account B's DeploymentRole
        → NOT from Account A anymore
```

## Code Example (Python/boto3)

```python
import boto3

# Step 1: Call STS to assume the role in Account B
sts_client = boto3.client('sts')

response = sts_client.assume_role(
    RoleArn='arn:aws:iam::222222222222:role/DeploymentRole',
    RoleSessionName='pipeline-deploy-2026',
    ExternalId='deploy-secret-123',
    DurationSeconds=3600
)

# Step 2: Extract temporary credentials
credentials = response['Credentials']

# Step 3: Create a new client USING those temp credentials
ecs_client = boto3.client(
    'ecs',
    aws_access_key_id=credentials['AccessKeyId'],
    aws_secret_access_key=credentials['SecretAccessKey'],
    aws_session_token=credentials['SessionToken']
)

# Step 4: Any API call here happens IN Account B
ecs_client.update_service(
    cluster='production',
    service='payments-api',
    taskDefinition='payments-api:42'
)
```

## CLI Example

```bash
# Assume the role
aws sts assume-role \
  --role-arn arn:aws:iam::222222222222:role/DeploymentRole \
  --role-session-name my-session \
  --external-id deploy-secret-123

# Export temp creds
export AWS_ACCESS_KEY_ID=ASIA...
export AWS_SECRET_ACCESS_KEY=xyz...
export AWS_SESSION_TOKEN=long-token...

# Now all commands run AS Account B's DeploymentRole
aws ecs list-clusters  # ← hits Account B
```

## Key Constraints

| Constraint | Value |
|-----------|-------|
| Max session duration (direct) | 12 hours (configurable on role) |
| Max session duration (role chaining) | **1 hour (hard limit, cannot increase)** |
| Temporary credentials | Auto-expire, cannot be revoked early |
| CloudTrail | Records who assumed, when, from where |
| Session name | Appears in CloudTrail (use meaningful names) |

## Role Chaining

```
Developer (Account A) → HubRole (Account B) → ProdRole (Account C)

First hop: Developer assumes HubRole → gets temp credentials
Second hop: HubRole assumes ProdRole → ALSO capped at 1hr (hard limit)

You CANNOT get a 12-hour session through chaining.
```

## How SSO Does It (Under the Hood)

```
Developer → clicks "Account B - PowerUser" in SSO portal
    │
    ├── SSO calls sts:AssumeRole on Account B's SSO-generated role
    ├── Gets temporary credentials
    ├── Injects them into your CLI/console session
    └── You're now "in" Account B with PowerUser permissions

Same mechanism, just automated by SSO.
```
