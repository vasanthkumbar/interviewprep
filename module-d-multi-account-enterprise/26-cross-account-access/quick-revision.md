# Cross-Account Access - Quick Revision
> Last-minute refresher. Read this 10 minutes before the interview.

---

## One-Liner

Cross-account access enables an identity in one AWS account to securely access resources or perform actions in another account without sharing long-term credentials.

---

## Three Mechanisms

| Mechanism | How It Works | Best For |
|-----------|-------------|----------|
| **Role Assumption (STS)** | Identity in Account A assumes a role in Account B via `sts:AssumeRole`; gets temporary creds | Performing actions (API calls) in another account |
| **Resource-Based Policy** | Resource in Account B grants access directly to a principal in Account A | S3, SQS, SNS, Lambda, KMS - no need to give up original permissions |
| **AWS RAM** | Owner shares resources (subnets, Transit GW, resolvers) with accounts/OU/org | Infrastructure sharing without duplication |

---

## Must-Remember Facts

| Fact | Detail |
|------|--------|
| **Both sides needed for role assumption** | Trust policy on the role (Account B) AND identity policy on the caller (Account A) |
| **Role chaining = 1 hour max** | When Role A assumes Role B assumes Role C, max session drops to 1 hour (cannot increase) |
| **KMS triple requirement** | Key policy + IAM policy on caller + grants (if used). All three layers evaluated |
| **RAM org sharing - no accept** | Resources shared within an Organization are auto-accepted; no manual acceptance needed |
| **VPC sharing: Owner vs Participant** | Owner: manages subnet, NACL, route tables. Participant: launches resources in shared subnet, manages own SGs/ENIs |
| **aws:PrincipalOrgID** | Condition key restricting access to any principal within your AWS Organization - use in resource policies to avoid listing every account |
| **ExternalId** | Prevents confused deputy attack; third-party provides a unique ID that must be passed in AssumeRole call |
| **IAM Access Analyzer** | Identifies resources shared externally; generates findings for cross-account/public access; can generate least-privilege policies |

---

## Decision Flowchart

```
Need cross-account access?
│
├─ Sharing infrastructure (subnets, TGW, Route53 resolvers)?
│   └─➜ Use AWS RAM
│
├─ Granting access to a specific resource (S3, SQS, KMS, Lambda)?
│   └─➜ Use Resource-Based Policy
│       (caller keeps original permissions - no privilege switching)
│
└─ Need to perform actions/API calls in another account?
    └─➜ Use IAM Role Assumption (STS)
        (caller temporarily becomes the role - loses original perms)
```

---

## Trust Policy Security Ranking (Best to Worst)

| Rank | Trust Principal | Why |
|------|----------------|-----|
| 1 (Best) | Specific role/user ARN | Exact identity, minimal blast radius |
| 2 | Account root + ExternalId condition | Prevents confused deputy; good for third parties |
| 3 | Account root (no conditions) | Any identity in that account with iam permission can assume |
| 4 | `aws:PrincipalOrgID` condition | Any identity in the entire org - broad but bounded |
| 5 (Worst) | Wildcard `*` | Never do this - anyone on the internet can assume |

---

## 5 Key Talking Points

1. **Role assumption is the standard pattern** - temporary credentials, auditable via CloudTrail, no long-term keys shared.
2. **Resource policies avoid the double-hop** - caller retains original identity and permissions (critical for S3 cross-account with KMS).
3. **RAM eliminates duplication** - share once, participants use in-place; no data copy or VPC peering needed for subnets.
4. **ExternalId is NOT a secret** - it prevents confused deputy by ensuring the trust relationship is intentional, not by being hidden.
5. **IAM Access Analyzer is your audit tool** - detects unintended external sharing; generates findings per resource type across account boundaries.

---

## Common Gotchas

- **Forgot the identity policy**: Trust policy alone is not enough; the calling principal also needs `sts:AssumeRole` permission.
- **KMS cross-account on S3**: Must grant both S3 bucket policy access AND KMS key policy access to the external account.
- **Role chaining session limit**: You cannot override the 1-hour cap when chaining roles regardless of MaxSessionDuration setting.
- **Resource policy + role assumption confusion**: With resource-based policies, the caller does NOT assume a role so they keep their original context. With role assumption, they lose it.
- **RAM sharing outside org**: Requires explicit acceptance by the receiving account (unlike within-org which auto-accepts).
- **S3 object ownership**: Cross-account PutObject with bucket-owner-full-control ACL or Bucket Owner Enforced setting, otherwise bucket owner cannot access the object.
- **Confused deputy without ExternalId**: Any customer of a third-party service could trick the service into accessing YOUR resources if ExternalId is missing.
