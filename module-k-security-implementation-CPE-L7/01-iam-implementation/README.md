# IAM Implementation

## Practical Patterns

### Service Role (for ECS/Lambda/EC2)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::my-app-bucket/*"
    },
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:us-east-1:111:secret:my-app-*"
    }
  ]
}
```

Key: scoped to SPECIFIC resources. Never `"Resource": "*"` in production.

### Permission Boundary (Delegated Admin)

```
Platform team sets boundary: "max you can do"
Dev team creates roles WITHIN boundary: "what I actually need"

Effective permission = IAM policy ∩ permission boundary
If boundary allows s3 + ec2 only → even "Action: *" only gets s3 + ec2
```

### Cross-Account Role Pattern

```
Trust policy + caller IAM + conditions (PrincipalOrgID, ExternalId, MFA)
See Module D Topic 26 for full deep-dive.
```

## Common Mistakes

```
├── Using *FullAccess managed policies in production (too broad)
├── Not using conditions (no IP restriction, no MFA requirement)
├── IAM users with access keys (use roles + SSO instead)
├── Sharing credentials between services (each service = own role)
├── Not scoping Resource (Resource: * = can access EVERYTHING)
└── Forgetting execution role vs task role (ECS confusion)
```

## Key Interview Points

1. "Least privilege: scope to specific actions + specific resources. Never * in production."
2. "Permission boundaries for delegated admin: teams create roles within platform-set ceiling."
3. "No IAM users. SSO for humans. Roles for services. Short-lived credentials only."
4. "Every service gets its own role. Never share credentials between applications."
