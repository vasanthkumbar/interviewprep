# KMS & Encryption

## Key Types

| Type | Managed By | Cross-Account | Use |
|------|-----------|---------------|-----|
| AWS-owned | AWS (invisible) | No | Default S3 encryption (free) |
| AWS-managed (aws/service) | AWS (visible in KMS) | No | Default per-service encryption |
| Customer-managed (CMK) | You | Yes (via key policy) | Cross-account, audit, rotation control |

## Envelope Encryption

```
How KMS encrypts large data:
1. You call KMS: "give me a data key"
2. KMS returns: plaintext data key + encrypted data key (encrypted by CMK)
3. You encrypt your data with the PLAINTEXT data key
4. You store: encrypted data + encrypted data key (discard plaintext key)
5. To decrypt: send encrypted data key to KMS → get plaintext key → decrypt data

Why? KMS can only encrypt 4KB directly. Envelope = encrypt anything.
```

## Key Policies (Critical for Cross-Account)

```
Key policy = who can USE this key (like a resource policy on the key)

For cross-account encrypted data sharing (S3, EBS snapshots):
├── Bucket/resource policy: allows external account to READ the resource
├── Key policy: allows external account to DECRYPT with this key
├── Caller's IAM: allows kms:Decrypt on the key ARN
└── ALL THREE required. Miss one = Access Denied.
```

## Key Interview Points

1. "Customer-managed CMK for: cross-account sharing, audit (CloudTrail logs every use), and custom rotation."
2. "Cross-account encryption requires THREE things: resource policy + key policy + caller IAM. Most common error source."
3. "Envelope encryption: KMS generates data key, you encrypt locally. KMS never sees your data."
4. "Enable default encryption per service (EBS, S3, RDS). Enforce via SCP (deny unencrypted create)."
5. "Key policy is the PRIMARY control on a KMS key. Without key policy granting access, IAM alone isn't enough."
