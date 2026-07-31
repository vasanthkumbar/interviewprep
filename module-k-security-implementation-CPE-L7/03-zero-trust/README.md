# Zero-Trust Implementation

## Principles

```
1. Never trust, always verify (even internal traffic)
2. Least privilege (minimum access needed, nothing more)
3. Assume breach (design as if attacker is already inside)
4. Verify explicitly (authenticate + authorize every request)
5. Microsegmentation (isolate at the smallest level possible)
```

## Implementation on AWS

```
Network level:
├── No flat networks (VPCs segmented via TGW route tables)
├── Network Firewall inspects ALL east-west traffic
├── Security groups: explicit allow only (implicit deny everything)
├── PrivateLink: services accessed via endpoint (not open network)
└── No public subnets for workloads (everything private)

Identity level:
├── Short-lived credentials only (no long-term access keys)
├── MFA everywhere (especially cross-account, break-glass)
├── IRSA for pods (per-service identity, not per-node)
├── Session policies (further restrict temporary credentials)
└── IAM Access Analyzer (detect over-permissive access)

Application level:
├── mTLS between services (App Mesh / service mesh)
├── Token-based auth (JWT with short expiry)
├── API Gateway + authorizer (validate every request)
└── WAF (inspect application-layer traffic)

Data level:
├── Encryption at rest (KMS mandatory, SCP enforced)
├── Encryption in transit (TLS, PrivateLink)
├── Data classification (tag sensitivity level)
└── Access logging (S3 access logs, CloudTrail data events)
```

## Zero-Trust Checklist for Landing Zone

```
□ No long-lived credentials (no IAM user access keys)
□ No public subnets for workloads
□ All cross-VPC traffic inspected (Network Firewall)
□ All AWS service access via VPC endpoints (not NAT/internet)
□ SCPs restrict regions, services, instance types
□ Security groups: explicit allow, deny all implicit
□ Encryption enforced via SCP (deny unencrypted resources)
□ All API access logged (CloudTrail)
□ All network traffic logged (VPC Flow Logs)
□ Cross-account access: MFA + PrincipalOrgID + specific role
□ Pod-level identity (IRSA, not node role)
□ Secrets in Secrets Manager (not env vars, not config files)
```

## Key Interview Points

1. "Zero-trust on AWS: no flat networks, no long-lived credentials, encrypt everything, log everything, verify every request."
2. "Implementation: TGW segmentation (network), short-lived credentials (identity), mTLS (application), KMS (data)."
3. "SCP is zero-trust at org level: deny by default what shouldn't exist (regions, instance types, public access)."
4. "Even internal traffic is untrusted: Network Firewall inspects east-west. Security groups deny all by default."
5. "Landing zone = zero-trust from day one. Retrofit is 10x harder than designing it in."
