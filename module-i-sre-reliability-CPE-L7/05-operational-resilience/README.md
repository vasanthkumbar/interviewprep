# Operational Resilience

## Game Days (Chaos Engineering)

```
Game Day: controlled experiment to test system resilience
├── Hypothesis: "If AZ-a fails, traffic shifts to AZ-b within 60 seconds"
├── Experiment: kill all instances in AZ-a
├── Observe: does ALB redirect? Do new instances launch?
├── Learn: what broke? What was slower than expected?
└── Improve: fix what failed before a real outage

Tools:
├── AWS Fault Injection Simulator (FIS): managed chaos
│   ├── Terminate instances
│   ├── Throttle API calls
│   ├── Inject CPU/memory stress
│   └── Disrupt networking
├── Gremlin: third-party chaos platform
└── Manual: delete instances, block ports, fill disks
```

## Runbooks vs Playbooks

```
Runbook: step-by-step for a SPECIFIC known issue
├── "Service X is returning 503: restart ECS service, check DB connections"
├── Written for: on-call engineer who may not be the expert
├── Format: numbered steps, decision tree, when to escalate
└── Automate: if same runbook executed 3+ times → Lambda/Step Functions

Playbook: guide for INVESTIGATING unknown issues
├── "System is slow: check these metrics, these logs, these services"
├── Written for: systematic troubleshooting approach
├── Format: investigation flowchart, what to check at each layer
└── Not automatable: requires human judgment
```

## Resilience Patterns

```
├── Retry with backoff: transient failures self-heal (don't hammer)
├── Circuit breaker: stop calling failed service (prevent cascade)
├── Bulkhead: isolate failures (one pool per dependency)
├── Timeout: don't wait forever (set aggressive timeouts)
├── Fallback: graceful degradation (cached response, default value)
├── Health checks: detect unhealthy early, remove from rotation
└── Immutable infrastructure: replace don't repair (new instance, not debug)
```

## Key Interview Points

1. "Game days quarterly: controlled failure to find weaknesses BEFORE real outages."
2. "FIS for managed chaos on AWS: terminate instances, inject latency, throttle APIs."
3. "Runbooks for known issues (automate them). Playbooks for investigation (guide humans)."
4. "Resilience patterns: retry + circuit breaker + timeout on every service call."
5. "Immutable infrastructure: if it's broken, replace it. Don't SSH in and debug."
