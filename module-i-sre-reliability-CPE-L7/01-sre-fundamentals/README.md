# SRE Fundamentals - SLIs, SLOs, SLAs, Error Budgets

## Definitions

```
SLI (Service Level Indicator): a measurement of service behavior
├── Example: "99.2% of requests completed in < 200ms"
├── It's a METRIC: measured, factual, time-bound
└── Choose SLIs that reflect USER EXPERIENCE

SLO (Service Level Objective): target value for an SLI
├── Example: "99.9% of requests must complete in < 200ms"
├── It's a GOAL: set by engineering + product
├── Not in a contract (internal target)
└── Should be achievable but stretching

SLA (Service Level Agreement): contractual promise with consequences
├── Example: "We guarantee 99.95% availability. Below = credits."
├── It's a CONTRACT: legal, with penalties
├── SLA < SLO (always set SLO higher than SLA as buffer)
└── Set by business/legal, not engineering

Error Budget: how much failure is ALLOWED before you violate SLO
├── SLO = 99.9% → Error budget = 0.1% (43.2 minutes/month of allowed downtime)
├── Budget remaining: deploy features, take risks
├── Budget exhausted: STOP deploying, focus on reliability
└── Drives: feature velocity vs reliability trade-off
```

## How They Work Together

```
SLI (what you measure)       → "Latency p99: 150ms"
SLO (what you target)        → "99.9% of requests < 200ms"
Error Budget (what's left)   → "0.1% = 43 min/month allowed failure"
SLA (what you promise)       → "99.95% uptime or credits" (lower than SLO)

If SLI drops below SLO:
├── Error budget consumed
├── If budget exhausted: halt deploys, focus reliability
└── Drives conversation: "do we ship features or fix reliability?"
```

## Common SLIs

| Service Type | SLI | Measurement |
|-------------|-----|-------------|
| API | Availability | % of requests returning non-5xx |
| API | Latency | p99 response time < threshold |
| Data pipeline | Freshness | % of data delivered within SLA |
| Storage | Durability | % of objects retained without loss |
| Batch job | Throughput | % of jobs completing within window |

## Key Interview Points

1. "SLI = measurement. SLO = target. SLA = contract. Error budget = allowed failure."
2. "Error budget drives the feature-vs-reliability trade-off. Budget gone = freeze deploys."
3. "SLO should be higher than SLA (buffer). If SLO = 99.9%, SLA might be 99.5%."
4. "Choose SLIs based on USER experience, not system metrics. Users care about latency, not CPU."
5. "Error budget is not punishment. It's permission to take calculated risks with deployments."
