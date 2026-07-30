# Trust Policy Conditions - ExternalId, PrincipalOrgID, Principal Explained

## Trust Policy Anatomy

```json
{
  "Effect": "Allow",
  "Principal": { ... },        ← WHO can assume this role
  "Action": "sts:AssumeRole",
  "Condition": {               ← EXTRA checks before allowing
    "StringEquals": {
      "sts:ExternalId": "...",       ← shared secret
      "aws:PrincipalOrgID": "..."    ← must be from my org
    }
  }
}
```

---

## Principal

**What it is:** Specifies WHO is allowed to assume this role.

```
Think of it as: "Who's knocking on my door?"
```

**Options:**

```json
// Trust a SPECIFIC role (most secure)
"Principal": { "AWS": "arn:aws:iam::111111111111:role/PipelineRole" }
// Only this exact role can assume.

// Trust an ENTIRE account (any role/user in that account)
"Principal": { "AWS": "arn:aws:iam::111111111111:root" }
// RISKY: any identity in that account can assume

// Trust an AWS SERVICE
"Principal": { "Service": "ec2.amazonaws.com" }
// For service-linked roles (e.g., instance profiles)

// Trust ANYONE (extremely dangerous)
"Principal": "*"
// NEVER without strict conditions
```

**Security ranking:**
```
SAFEST:  Trust specific role ARN → only ONE role can assume
OKAY:    Trust account root → any identity in that account can assume
DANGER:  Trust * → anyone in the world (needs strict conditions)
```

---

## ExternalId

**What it is:** A shared secret between you and the caller. Like a password for role assumption.

### The Confused Deputy Problem It Solves

```
WITHOUT ExternalId:

You hire ThirdPartyService to manage your infra.
You create a role: "Allow ThirdPartyService's account to assume"

Attacker also uses ThirdPartyService.
Attacker gives ThirdPartyService YOUR role ARN.
ThirdPartyService (confused) assumes YOUR role on behalf of attacker.

    Attacker → ThirdPartyService → YOUR role → Your data!

WITH ExternalId:

You set condition: ExternalId must be "secret-abc-123"
You tell ThirdPartyService: "Use ExternalId: secret-abc-123"

Attacker gives ThirdPartyService your role ARN.
ThirdPartyService uses ATTACKER's ExternalId (different).
→ Condition fails → Access Denied!

    Attacker → ThirdPartyService → Wrong ExternalId → BLOCKED!
```

### Who Controls What

```
YOU (account owner) control:
├── Generate the ExternalId value (any unique string)
├── Put it in the trust policy
└── Give it to the vendor

VENDOR controls:
├── Storing it in their config
└── Passing it in every AssumeRole call
```

### What Value to Use

```
Good values:
├── UUID: "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
├── Contract ref: "vendor-contract-2026-acme-prod"
├── Random: "xK9mP2vL8nQ4wR7j"

Bad values:
├── Your account ID (public info)
├── "password" (guessable)
├── Something the vendor picks (YOU must control it)
```

### When to Use

```
External third party → ALWAYS use ExternalId
Your own internal accounts → Use PrincipalOrgID instead (simpler)
```

---

## PrincipalOrgID (aws:PrincipalOrgID)

**What it is:** Ensures the caller belongs to YOUR AWS Organization.

```
Think of it as: "You must be from my company to enter"
```

### Where to Find Your OrgID

```bash
aws organizations describe-organization --query 'Organization.Id'
# Returns: "o-abc123def"
```

Or: AWS Console → Organizations → Dashboard → Organization ID

### How It Works

```
Account 111111111111 (Prod)     → belongs to o-abc123def ✓ ALLOWED
Account 222222222222 (Dev)      → belongs to o-abc123def ✓ ALLOWED
Account 333333333333 (Sandbox)  → belongs to o-abc123def ✓ ALLOWED
Account 999999999999 (Attacker) → belongs to o-zzz999xxx ✗ DENIED
```

### Why It's Powerful

```
Traditional: list every account ID (update every time)
  "Principal": {
    "AWS": [
      "arn:aws:iam::111111111111:root",
      "arn:aws:iam::222222222222:root",
      ... (1000 entries, update constantly)
    ]
  }

PrincipalOrgID: one condition covers ALL current + future org accounts
  "Condition": { "StringEquals": { "aws:PrincipalOrgID": "o-abc123def" } }
  → New account added to org? Automatically included.
  → Account leaves org? Automatically excluded.
```

### Not a Secret

```
OrgID (o-abc123def):
├── Same for ALL accounts in your org
├── NOT sensitive (visible in CloudTrail, policies)
├── Cannot be changed
└── Created when you create an Organization
```

---

## All Conditions Compared

| Condition | What It Checks | When to Use |
|-----------|---------------|-------------|
| `Principal` | WHO is calling | Always (required) |
| `sts:ExternalId` | Shared secret matches | Third-party vendor access |
| `aws:PrincipalOrgID` | Caller is in my Org | Internal cross-account |
| `aws:MultiFactorAuthPresent` | Caller used MFA | Human access to sensitive roles |
| `aws:MultiFactorAuthAge` | MFA done recently (seconds) | Break-glass (MFA within 5 min) |
| `aws:SourceIp` | Request from specific IP | Corporate network restriction |
| `aws:PrincipalOrgPaths` | Caller in specific OU path | Only prod OU can assume prod roles |
| `aws:PrincipalTag/key` | Caller has specific tag | ABAC (attribute-based access) |

### Where to Find All Available Condition Keys

- **Global keys (aws:*)**: https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html
- **STS keys (sts:*)**: https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_iam-condition-keys.html
- **Any service**: https://docs.aws.amazon.com/service-authorization/latest/reference/reference.html

---

## Complete Policy Example (All Three Together)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::464622532012:role/DatadogIntegrationRole"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "sts:ExternalId": "datadog-prod-xK9mP2vL",
          "aws:PrincipalOrgID": "o-abc123def"
        }
      }
    }
  ]
}
```

**Note:** In practice, ExternalId OR PrincipalOrgID, not usually both:
- ExternalId → vendor NOT in your org
- PrincipalOrgID → your own internal accounts

---

## Real-World Examples

### Internal CI/CD (your own accounts)
```json
{
  "Principal": { "AWS": "arn:aws:iam::999999999999:role/CICDPipelineRole" },
  "Action": "sts:AssumeRole",
  "Condition": {
    "StringEquals": { "aws:PrincipalOrgID": "o-abc123def" }
  }
}
```

### Third-Party Vendor
```json
{
  "Principal": { "AWS": "arn:aws:iam::VENDOR_ACCOUNT:role/VendorRole" },
  "Action": "sts:AssumeRole",
  "Condition": {
    "StringEquals": { "sts:ExternalId": "vendor-contract-2026-xyz" }
  }
}
```

### Break-Glass Emergency Access
```json
{
  "Principal": { "AWS": "arn:aws:iam::AUDIT_ACCOUNT:root" },
  "Action": "sts:AssumeRole",
  "Condition": {
    "Bool": { "aws:MultiFactorAuthPresent": "true" },
    "NumericLessThan": { "aws:MultiFactorAuthAge": "300" },
    "StringEquals": { "aws:PrincipalOrgID": "o-abc123def" }
  }
}
```

### Only Production OU Accounts
```json
{
  "Principal": { "AWS": "*" },
  "Action": "sts:AssumeRole",
  "Condition": {
    "StringEquals": { "aws:PrincipalOrgID": "o-abc123def" },
    "ForAnyValue:StringLike": {
      "aws:PrincipalOrgPaths": "o-abc123def/r-root/ou-workloads/ou-production/*"
    }
  }
}
```
