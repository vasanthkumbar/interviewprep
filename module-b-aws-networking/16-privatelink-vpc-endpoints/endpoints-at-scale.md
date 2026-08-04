# VPC Endpoints at Scale - Cost Optimization

## The Problem

```
Without endpoints: Pod → NAT ($0.045/GB) → Internet → S3
With endpoint:     Pod → Gateway Endpoint → S3 (FREE, direct, private)

50 accounts × 500GB S3 traffic/month through NAT = $1,125/month wasted
Gateway endpoint for S3: $0. Always add it.
```

## Two Types

```
Gateway (FREE): S3 + DynamoDB only. Route-table based. Always deploy.
Interface ($7.30/month/AZ): everything else (ECR, Logs, STS, KMS). ENI-based.
```

## Cost at Scale (Interface Endpoints)

```
Per-VPC: 6 endpoints × 3 AZ × $7.30 = $131/month per VPC
50 VPCs: $6,570/month ← expensive

Solution: CENTRALIZE in shared VPC
├── 6 endpoints in ONE VPC = $131/month (not $6,570)
├── Route53 Private Hosted Zone: override DNS to point to shared endpoints
├── Share zone via RAM → all VPCs use shared endpoints via TGW
└── Trade-off: TGW hop ($0.02/GB) but massive savings on endpoint hourly

Best approach (hybrid):
├── Gateway (S3, DDB): per-VPC (free, always)
├── Interface (ECR, Logs, STS): centralized (cost savings)
├── Sensitive (KMS, Secrets Manager): per-VPC (keep secrets traffic local)
```

## Must-Have Endpoints for EKS Private Subnets

```
Without these + no NAT = pods BREAK:
├── S3 (gateway) - ECR images stored in S3
├── ecr.api + ecr.dkr - pull container images
├── logs - ship CloudWatch logs
├── sts - assume IAM roles (IRSA)
├── ssm + ssmmessages - Session Manager access
└── kms - encryption/decryption
```

## Endpoint Policies (Prevent Data Exfiltration)

```
S3 endpoint policy: only allow company-owned buckets
├── Pod tries s3://attacker-bucket → DENIED by endpoint policy
├── Network-level control independent of IAM
└── Even if IAM allows s3:* → endpoint blocks non-company buckets
```

## Safety Net

```
VPC endpoints work even if NAT/egress is down:
├── S3 endpoint: direct (gateway, no NAT needed)
├── ECR endpoint: pods pull images without internet
├── Logs endpoint: logs ship without internet
├── STS endpoint: role assumption works without internet
└── Egress failure → external APIs break, but AWS services STILL WORK
```

## Interview Lines

1. "Gateway endpoints (S3, DDB) in every VPC. Free. Eliminates NAT processing. No reason not to."
2. "Interface endpoints centralized in shared VPC at scale. Per-VPC = $6,570/month vs shared = $131/month."
3. "Endpoint policies prevent exfiltration: only company buckets accessible. Network control independent of IAM."
4. "EKS private subnets: must have S3 + ECR + Logs + STS endpoints. Without them + no NAT = pods can't function."
5. "Endpoints are your safety net: if centralized egress fails, AWS service calls still work via endpoints."
