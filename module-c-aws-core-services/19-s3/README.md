# S3

## Storage Classes

| Class | Cost/GB | Use | Retrieval |
|-------|---------|-----|-----------|
| Standard | $0.023 | Frequently accessed | Instant |
| Intelligent-Tiering | $0.023 (auto-moves) | Unknown access patterns | Instant |
| Standard-IA | $0.0125 | < 1 access/month | Instant, $0.01/GB retrieval |
| Glacier Instant | $0.004 | Archive, rare but fast access | Instant |
| Glacier Flexible | $0.0036 | Archive | Minutes to hours |
| Glacier Deep | $0.00099 | Compliance archive | 12 hours |

## Security (Critical for Interview)

```
Block Public Access (account level + bucket level):
├── BlockPublicAcls: true
├── IgnorePublicAcls: true
├── BlockPublicPolicy: true
├── RestrictPublicBuckets: true
└── Enable ALL FOUR at account level via SCP enforcement

Encryption:
├── SSE-S3: AWS-managed key (default, free)
├── SSE-KMS: customer-managed key (audit, cross-account control)
└── Bucket policy: deny PutObject without encryption

Bucket Policy + IAM:
├── Both evaluated together
├── Explicit deny wins
├── Use for cross-account access
└── Endpoint policy restricts which buckets VPC can access (prevent exfil)
```

## Key Patterns

```
├── Lifecycle rules: Standard → IA (30 days) → Glacier (90 days) → Delete (365)
├── Replication: CRR for DR (async, minutes lag). SRR for compliance copies.
├── Versioning: enable for production (recover from accidental deletes)
├── Object Lock: WORM compliance (can't delete even with root access)
├── Access Points: per-team access without complex bucket policies
└── S3 + CloudFront: static websites, media delivery
```
