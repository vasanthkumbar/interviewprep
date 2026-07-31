# PrivateLink & VPC Endpoints - Quick Revision

## One-Liner

VPC Endpoints = private access to AWS services (no NAT, no internet). PrivateLink = expose your service to other accounts privately (no TGW, no peering).

## Must-Remember

- Gateway endpoints: S3 + DynamoDB only. FREE. Route-table based.
- Interface endpoints: everything else. $0.01/hr/AZ + $0.01/GB. ENI-based.
- PrivateLink: producer (NLB + endpoint service) ↔ consumer (interface endpoint)
- PrivateLink works with overlapping CIDRs (TGW does NOT)
- Endpoint policies: restrict WHAT the endpoint allows (prevent exfil to attacker buckets)
- Private DNS: enable so `service.amazonaws.com` resolves to private IP automatically

## Decision

```
S3/DynamoDB → Gateway endpoint (free, always add)
Other AWS service → Interface endpoint
Expose your service to other accounts → PrivateLink (producer/consumer)
Full VPC-to-VPC connectivity → TGW (not PrivateLink)
Overlapping CIDRs → PrivateLink (only option)
```

## Cost (50 accounts)

```
Per-VPC: 50 × 8 endpoints × $7.30 = $2,920/month
Centralized: 8 endpoints × $7.30 = $58/month
Hybrid: gateway per-VPC (free) + centralized interface = ~$500/month
```

## Talking Points
1. "Gateway for S3/DDB (free), interface for everything else"
2. "PrivateLink for per-service access, TGW for full connectivity"
3. "Endpoint policies prevent exfiltration (network-level, independent of IAM)"
4. "PrivateLink handles CIDR overlaps - TGW can't"
5. "Centralize endpoints to save cost, per-VPC for security-sensitive (KMS)"
