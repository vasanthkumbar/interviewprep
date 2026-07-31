# IAM Deep Dive

## Core Concepts

```
Principal: who is making the request (user, role, service)
Action: what they want to do (s3:GetObject)
Resource: what they want to do it to (arn:aws:s3:::bucket/*)
Condition: under what circumstances (time, IP, MFA, tag)
Effect: Allow or Deny (Deny always wins)
```

## Policy Evaluation Logic

```
1. Start with implicit DENY (everything denied by default)
2. Evaluate all applicable policies:
   ├── Identity-based (attached to user/role)
   ├── Resource-based (on the resource itself)
   ├── Permission boundaries (max allowed)
   ├── Session policies (temporary restriction)
   ├── SCPs (organization-level ceiling)
   └── VPC endpoint policies (network-level)
3. Any EXPLICIT Deny? → DENIED (game over)
4. Any Allow? → ALLOWED
5. No Allow found? → DENIED (implicit)

Formula: Effective = Identity ∩ SCP ∩ Permission Boundary ∩ Resource
         (intersection of ALL must allow, ANY can deny)
```

## Permission Boundaries

```
Permission boundary: max permissions a role CAN have (even if IAM policy is broader)

Use case: delegated administration
├── Platform team sets boundary: "max you can do is ec2:* and s3:*"
├── Dev team creates their own roles within that boundary
├── Even if dev team writes "Action: *" → boundary limits to ec2 + s3
└── Platform team controls the CEILING, dev team fills within it
```

## Trust Policies (Cross-Account Roles)

```
Who can ASSUME this role:
├── Principal: specific role ARN, account root, or service
├── Condition: PrincipalOrgID, ExternalId, MFA
└── Both trust policy AND caller's IAM must allow
```

## Key Interview Points

1. "Policy evaluation: explicit deny wins. Then all policies intersect. SCP is ceiling, IAM is the actual grant."
2. "Permission boundaries for delegated administration: teams create roles within guardrails."
3. "Cross-account: trust policy (who can assume) + IAM (what caller can do) - both required."
4. "Least privilege: start with zero, add what's needed. Never use *FullAccess in production."
5. "Condition keys: PrincipalOrgID for internal, ExternalId for vendors, MFA for sensitive roles."
