# Encryption & Key Management

## Encryption at Rest

| Service | Encryption | Key Options |
|---------|-----------|-------------|
| EBS | AES-256 | Default key (aws/ebs) or CMK |
| S3 | SSE-S3, SSE-KMS, SSE-C | AWS-managed or CMK |
| RDS | AES-256 | Default key or CMK |
| DynamoDB | AES-256 | AWS-owned, AWS-managed, or CMK |
| Secrets Manager | AES-256 | Default or CMK |
| EFS | AES-256 | Default or CMK |

**CMK (Customer-Managed Key) when:**
- Cross-account sharing needed (key policy grants other accounts)
- Custom rotation schedule required
- Audit who used the key (CloudTrail for every API call)
- Compliance requires customer-controlled keys

## Enforcing Encryption (SCP)

```json
{
  "Sid": "DenyUnencryptedEBS",
  "Effect": "Deny",
  "Action": "ec2:CreateVolume",
  "Resource": "*",
  "Condition": {
    "Bool": { "ec2:Encrypted": "false" }
  }
}
```

## Cross-Account Encryption (Triple Requirement)

```
For Account B to read encrypted data in Account A:
1. Resource policy (S3 bucket): allows Account B to GetObject ✓
2. Key policy (KMS CMK): allows Account B to Decrypt ✓
3. IAM policy (in Account B): allows kms:Decrypt on Account A's key ✓

ALL THREE required. Miss one = Access Denied.
```

## Key Rotation

```
AWS-managed keys: auto-rotated yearly (you can't control schedule)
Customer-managed keys: enable auto-rotation (yearly) or manual rotation
Rotation doesn't re-encrypt existing data (old key version still decrypts old data)
```

## Key Interview Points

1. "CMK for: cross-account, audit trail, custom rotation. AWS-managed for: simple, single-account."
2. "Enforce via SCP: deny unencrypted resource creation. Prevents at API level."
3. "Cross-account needs triple: resource policy + key policy + caller IAM."
4. "Enable default encryption at account level (EBS, S3). Belt + SCP suspenders."
5. "Rotation doesn't re-encrypt. Old versions kept. KMS manages version history."
