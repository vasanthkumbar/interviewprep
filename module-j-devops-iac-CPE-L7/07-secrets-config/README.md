# Secrets & Config Management

## Where to Store What

| Type | Store In | Example |
|------|----------|---------|
| Secrets (passwords, API keys) | Secrets Manager | DB password, third-party API key |
| Config (non-sensitive) | SSM Parameter Store | feature flags, endpoint URLs |
| Infrastructure secrets | Terraform state (encrypted) | resource IDs, ARNs |
| Application env vars | ECS task def / Lambda env | PORT=8080, LOG_LEVEL=info |
| NEVER in | Git, .env files, container images | ❌ |

## Secrets Manager

```
Features:
├── Automatic rotation (Lambda rotates periodically)
├── Cross-account access (resource policy)
├── Versioning (roll back if rotation breaks)
├── Encryption (KMS, you choose the key)
├── Audit (CloudTrail logs every GetSecretValue)
└── Cost: $0.40/secret/month + $0.05/10K API calls

Pattern:
├── Store: DB credentials, API keys, certificates
├── Reference in ECS: secrets field → Secrets Manager ARN
├── Reference in Lambda: SDK call at init (cache for container reuse)
├── Reference in CloudFormation: dynamic reference {{resolve:secretsmanager:name}}
└── Rotation: every 30 days for DB passwords (built-in Lambda rotators)
```

## SSM Parameter Store

```
Features:
├── Free tier (standard parameters, up to 10K)
├── Hierarchical: /app/prod/db/host, /app/prod/db/port
├── Types: String, StringList, SecureString (encrypted)
├── Versioning: access specific version or latest
└── Integration: ECS, Lambda, CloudFormation, CodeBuild

Pattern:
├── Store: configuration values, feature flags, endpoints
├── Hierarchy: /{env}/{app}/{setting}
├── SecureString: for semi-sensitive (encrypted with KMS)
└── Use over Secrets Manager when: no rotation needed, cost-sensitive
```

## Key Interview Points

1. "Secrets Manager for secrets needing rotation (DB passwords, API keys). Parameter Store for config."
2. "Never secrets in Git, env vars in Dockerfiles, or hardcoded. Always reference from Secrets Manager."
3. "Auto-rotation every 30 days for database credentials. Built-in Lambda rotators."
4. "Cross-account secrets: resource policy on secret allows specific role ARN from other account."
5. "ECS injects secrets at task launch via execution role → Secrets Manager."
