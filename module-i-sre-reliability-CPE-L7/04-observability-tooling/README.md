# Observability Tooling (CloudWatch, X-Ray, Grafana)

## CloudWatch (AWS Native)

```
Metrics:
├── Default: EC2 (CPU, network), RDS (connections, IOPS), ALB (request count)
├── Custom: push your own (EMF, PutMetricData)
├── High-resolution: 1-second granularity (for latency-sensitive)
└── Math expressions: derived metrics (error_rate = 5xx / total * 100)

Alarms:
├── Metric alarm: "if CPU > 80% for 5 min → alert"
├── Composite alarm: "if ALB 5xx > 5% AND latency > 2s → P1 alert"
├── Anomaly detection: ML-based (alerts on unusual patterns)
└── Actions: SNS → PagerDuty, Lambda (auto-remediate), ASG scaling

Logs:
├── Log Groups: per application/service
├── Log Insights: SQL-like query (fast, last 7 days default)
├── Subscription filters: real-time streaming to Lambda/OpenSearch
├── Cross-account: centralize via subscription + destination account
└── Retention: set per group (1 day to 10 years)

Dashboards:
├── Per-service: golden signals (latency, errors, traffic, saturation)
├── Executive: overall system health, SLO compliance
├── Incident: real-time during P1 (latency breakdown, error sources)
└── Cross-account: CloudWatch cross-account observability
```

## X-Ray (Distributed Tracing)

```
What it shows: request path across services with timing per hop

Example trace:
Client → API Gateway (5ms) → Lambda (200ms) → DynamoDB (15ms)
                                    → S3 (50ms)
                                    → External API (800ms) ← bottleneck!

Use for:
├── "Why is this API slow?" → trace shows which downstream service is slow
├── "Where do errors originate?" → trace shows which service errored
├── Dependency map: auto-generated service graph
└── Sampling: not every request traced (1% default, configurable)
```

## Grafana

```
Why Grafana alongside CloudWatch:
├── Unified dashboards (AWS + on-prem + K8s in one view)
├── Better visualization (more chart types, annotations)
├── Alerting (can alert on CloudWatch metrics via Grafana)
├── Multi-data-source (Prometheus + CloudWatch + OpenSearch in one dashboard)
└── Amazon Managed Grafana: no server management

Pattern:
├── CloudWatch: metric storage + alarms + auto-actions
├── Grafana: visualization + cross-source dashboards
├── Prometheus: K8s-native metrics (scraped from pods)
└── X-Ray: distributed traces
```

## Key Interview Points

1. "CloudWatch for metrics + alarms + auto-actions. Grafana for visualization + multi-source."
2. "Composite alarms reduce noise: page only when multiple signals confirm an issue."
3. "X-Ray for distributed tracing: find which service in the chain is the bottleneck."
4. "Log Insights for quick queries. OpenSearch for full-text search across services."
5. "Cross-account observability: centralize dashboards but keep alarms local (faster action)."
