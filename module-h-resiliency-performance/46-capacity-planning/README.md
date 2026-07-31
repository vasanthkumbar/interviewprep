# Capacity Planning

## Approach

```
1. Baseline: what's current usage? (CloudWatch metrics: CPU, memory, connections)
2. Headroom: add 30-50% above peak for unexpected growth
3. Growth forecast: based on business projections (monthly growth rate)
4. Load test: validate capacity under expected peak + growth
5. Auto-scaling: set policies to handle demand dynamically
6. Review: quarterly revisit (right-size based on actual usage)
```

## Load Testing

```
Tools:
├── K6 (developer-friendly, scripted scenarios)
├── Locust (Python-based, distributed)
├── Artillery (JS-based, cloud-native)
└── AWS Distributed Load Testing (CloudFormation-based)

What to test:
├── Normal load (baseline - are resources sized correctly?)
├── Peak load (2-3x normal - does auto-scaling respond?)
├── Spike load (10x sudden - does system degrade gracefully?)
├── Soak test (sustained load 24-48hrs - memory leaks? connection exhaustion?)
└── Breakpoint (increase until failure - know your limits)
```

## Auto-Scaling Strategies

```
Target tracking: "keep CPU at 70%" (simplest, most common)
├── Below 70%: scale in (remove instances)
├── Above 70%: scale out (add instances)
└── AWS manages the math

Step scaling: "if CPU > 80% for 5 min, add 2 instances"
├── More control over scaling steps
├── Faster response for known patterns
└── More complex to configure

Predictive scaling: "based on history, scale up at 9am every Monday"
├── Pre-scales before demand hits
├── Good for predictable patterns (business hours, batch jobs)
└── Combined with target tracking for unexpected spikes
```

## Key Interview Points

1. "Load test to find limits. Auto-scale for dynamic demand. Right-size for steady state."
2. "Target tracking at 70% CPU is the starting point. Adjust based on actual patterns."
3. "Soak tests catch: memory leaks, connection pool exhaustion, disk fill-up."
4. "Pre-build headroom: don't run at 95% expecting auto-scale to save you (scale-out takes time)."
5. "Capacity review quarterly with Compute Optimizer recommendations."
