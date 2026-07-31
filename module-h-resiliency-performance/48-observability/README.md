# Observability

## Three Pillars

```
METRICS: numerical measurements over time (CPU %, request count, latency)
├── CloudWatch Metrics (AWS native)
├── Prometheus + Grafana (open-source, K8s native)
└── Datadog, New Relic (SaaS)

LOGS: textual records of events (error messages, access logs, audit trails)
├── CloudWatch Logs (AWS native)
├── OpenSearch (search + analyze)
├── S3 + Athena (cheap archive + query)
└── Splunk, ELK (enterprise)

TRACES: request path across services (which service took how long)
├── X-Ray (AWS native)
├── OpenTelemetry (open standard, vendor-neutral)
├── Jaeger, Zipkin (open-source)
└── Datadog APM (SaaS)
```

## What to Monitor (Golden Signals)

```
Latency: how long requests take (p50, p95, p99)
Traffic: how much demand (requests/sec, concurrent users)
Errors: how many failures (5xx rate, error count)
Saturation: how full the system is (CPU %, memory %, disk %, connections)
```

## Alarming Strategy

```
├── Critical (pages on-call): service DOWN, error rate > 10%, latency p99 > 5s
├── Warning (ticket created): error rate > 2%, latency p99 > 2s, CPU > 80%
├── Info (dashboard only): traffic anomalies, scaling events, deployments
└── Don't alert on: individual instance issues (let auto-healing handle)
```

## Enterprise Observability Architecture

```
┌──────────────────────────────────────────────────┐
│ Each Application Account                          │
│ ├── CloudWatch Metrics + Alarms (local)          │
│ ├── CloudWatch Logs (local, subscription filter) │
│ └── X-Ray traces (local)                         │
└─────────────────────┬────────────────────────────┘
                      │ cross-account subscription
                      ▼
┌──────────────────────────────────────────────────┐
│ Central Observability Account                     │
│ ├── CloudWatch cross-account dashboard           │
│ ├── OpenSearch: aggregated logs (searchable)     │
│ ├── Grafana: unified dashboards (metrics + logs) │
│ ├── PagerDuty integration (alerting)             │
│ └── S3: long-term log archive (compliance)       │
└──────────────────────────────────────────────────┘
```

## Key Interview Points

1. "Three pillars: metrics (what's happening), logs (why), traces (where in the call chain)."
2. "Golden signals: latency, traffic, errors, saturation. Alert on these, not vanity metrics."
3. "Centralize observability: cross-account CloudWatch + OpenSearch for unified view."
4. "Page only for user-impacting issues. Warn for degradation. Info for awareness."
5. "OpenTelemetry as standard: vendor-neutral traces/metrics. Avoids lock-in to one APM tool."
