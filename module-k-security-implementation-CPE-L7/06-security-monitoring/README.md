# Security Monitoring

## Service Map

| Service | What It Does |
|---------|-------------|
| GuardDuty | Threat detection (ML-based anomaly: unusual API calls, crypto mining, C2) |
| Security Hub | Aggregates findings from GuardDuty, Config, Inspector, third-party |
| IAM Access Analyzer | Finds resources shared externally (unintended public/cross-account) |
| CloudTrail | API audit trail (who did what, when, from where) |
| Config | Configuration compliance (is resource configured correctly?) |
| Inspector | Vulnerability scanning (EC2 instances, containers, Lambda) |
| Detective | Investigate security findings (relationship graphs, timelines) |
| Macie | Sensitive data discovery (finds PII in S3) |

## Enterprise Setup

```
Central Security Account (delegated admin):
├── GuardDuty: org-wide, all accounts enrolled
├── Security Hub: aggregates findings from all accounts
├── IAM Access Analyzer: org-level zone of trust
├── Config Aggregator: compliance across all accounts
└── Inspector: org-wide vulnerability scanning

Each workload account:
├── GuardDuty detector (member)
├── Config recorder (local + reports to aggregator)
├── CloudTrail (org trail from management account)
└── Findings flow → Security Hub → central account
```

## Alerting Architecture

```
Finding generated (any account)
    ↓
Security Hub (central account)
    ↓
EventBridge rule (filter by severity)
    ├── CRITICAL → PagerDuty → immediate response
    ├── HIGH → SNS → security team channel
    ├── MEDIUM → Jira ticket (investigate within 24hrs)
    └── LOW → dashboard only (weekly review)
```

## Key Interview Points

1. "GuardDuty for threats (ML). Config for compliance. Security Hub aggregates everything."
2. "Delegated admin in Security account. Not management account (reduce exposure)."
3. "Severity-based response: critical = page immediately. Low = weekly review."
4. "IAM Access Analyzer: catches unintended external access (public S3, open roles)."
5. "Org-wide from day one: GuardDuty + Config + CloudTrail in every account automatically."
