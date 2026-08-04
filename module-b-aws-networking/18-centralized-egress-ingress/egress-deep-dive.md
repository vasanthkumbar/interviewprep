# Centralized Egress - Cost Math & Failure Handling

## Cost Comparison

```
PER-VPC NAT (50 accounts):
├── 50 VPCs × 3 AZ = 150 NATs × $32/month = $4,800/month (hourly)
├── Plus data processing: $0.045/GB
└── No central visibility

CENTRALIZED (1 egress VPC):
├── 3 NATs = $96/month (hourly)
├── TGW processing: $0.02/GB (extra cost)
├── NAT processing: $0.045/GB (still applies)
├── 10TB example: $96 + $200 (TGW) + $450 (NAT) = $746/month
└── Savings: ~$4,000/month (85% reduction)
```

## Break-Even

```
Centralized wins: most VPCs (< 5TB/month outbound)
Per-VPC wins: extremely high-volume VPCs (> 50TB/month)
  Because: TGW adds $0.02/GB ON TOP of NAT $0.045/GB
  High-volume: extra TGW cost exceeds per-VPC NAT hourly savings

Hybrid: centralize for most. Keep per-VPC NAT for 1-2 data-heavy exceptions.
```

## If Centralized Egress Goes Down

```
Risk: all 50 VPCs lose internet simultaneously.
Why it rarely happens: NAT is AWS-managed, multi-AZ, extremely reliable.
Most real failures: human error (route table change), not infrastructure.

Mitigations:
├── Multi-AZ NAT (baseline): 3 NATs in egress VPC, handles AZ failure
├── Dual egress VPCs: primary + secondary, auto-failover via Lambda
├── Critical apps: local NAT as fallback (2-3 VPCs only)
├── VPC endpoints: AWS services work even if NAT is down (safety net)
├── Monitoring: CloudWatch alarm on NAT BytesOut = 0 → auto-remediate
├── IaC only: routes managed by Terraform, SCP blocks manual changes
└── Detection → failover: < 2 minutes (automated)
```

## Return Traffic

```
Pod (10.1.0.5) calls api.stripe.com:
├── Outbound: pod → TGW → egress VPC → NAT (translates 10.1.0.5 → public 54.x.x.x) → Stripe
├── Return: Stripe → 54.x.x.x → IGW → NAT (translates back → 10.1.0.5) → TGW → pod
└── NAT is stateful: remembers the mapping. Automatic. No config needed.
```

## Interview Lines

1. "Centralized egress: 3 NATs instead of 150. Saves $4K+/month. One exit point = full visibility of all outbound."
2. "Break-even: centralized wins for <5TB/month VPCs. High-volume exceptions keep per-VPC NAT."
3. "Failure mitigation: multi-AZ NAT + dual egress VPCs + VPC endpoints as safety net. Most failures are human error (prevented by IaC + SCP)."
4. "Combine with inspection: outbound goes through Network Firewall (domain allow-list) THEN NAT. Can't call unapproved domains."
5. "VPC endpoints = insurance: S3, ECR, Logs work even if entire egress path fails. AWS services independent of NAT."
