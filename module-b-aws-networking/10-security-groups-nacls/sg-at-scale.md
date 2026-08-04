# Security Groups at Scale

## Key Patterns

```
Within VPC: reference SGs (not CIDRs). Self-maintaining as apps scale.
Cross-VPC: use prefix lists (update once, all SGs updated automatically).
Default SG: empty it (deny-all). Never use. Config rule validates.
3-tier: ALB-SG → App-SG → DB-SG. Each tier only allows from previous.
Audit: Config rules detect 0.0.0.0/0. Auto-remediate or alert.
Changes: Terraform only. SCP blocks console changes. CloudTrail alerts.
Limits: 60 rules/SG. Optimize with prefix lists + SG references.
```

## Interview Lines

1. "SG referencing within VPC (not CIDRs): app scales → DB SG unchanged. Cross-VPC: prefix lists (update once, all SGs benefit)."
2. "Default SG must be empty. Never attach it. Config rule validates continuously."
3. "Config rules audit all SGs org-wide. Auto-remediate unauthorized 0.0.0.0/0 rules. CloudTrail alerts on changes."
4. "SGs in Terraform only. SCP blocks console ec2:AuthorizeSecurityGroupIngress except from pipeline role."
5. "Three-tier pattern: internet → ALB-SG → App-SG → DB-SG. Each layer only allows from the previous. Minimum privilege."
