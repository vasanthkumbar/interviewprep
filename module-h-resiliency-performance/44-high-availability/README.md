# High Availability Patterns

## HA Levels

```
Single AZ:         SLA ~99.5% (AZ failure = down)
Multi-AZ:          SLA ~99.99% (one AZ fails, others serve)
Multi-Region:      SLA ~99.999% (region fails, other region serves)
Active-Active MR:  Near 100% (no failover needed, both always serving)
```

## Multi-AZ Pattern (Standard for Production)

```
┌─────────────────────────────────────────┐
│              Region: us-east-1           │
│                                         │
│  AZ-a         AZ-b         AZ-c        │
│  ┌─────┐     ┌─────┐     ┌─────┐      │
│  │EC2/ECS│   │EC2/ECS│   │EC2/ECS│     │
│  └──┬──┘     └──┬──┘     └──┬──┘      │
│     └────────────┼────────────┘         │
│                  │                       │
│          ┌───────┴──────┐               │
│          │     ALB      │ (spans AZs)   │
│          └──────────────┘               │
│                                         │
│  RDS Multi-AZ:                          │
│  Primary (AZ-a) → Standby (AZ-b)       │
│  Auto-failover: ~60 seconds             │
│                                         │
└─────────────────────────────────────────┘
```

## Blast Radius Thinking

```
Question: "What's the impact if X fails?"

├── Single instance fails: auto-replaced by ASG (seconds)
├── Single AZ fails: ALB routes to other AZs (instant)
├── Database primary fails: RDS Multi-AZ failover (60 sec)
├── Entire region fails: Route53 failover to DR (60 sec DNS)
├── Single service fails: circuit breaker protects callers
└── DDoS attack: Shield + WAF absorb at edge

Design principle: no SINGLE component failure takes down the service.
```

## Anti-Patterns

```
├── Single NAT Gateway (AZ failure = all outbound breaks)
│   Fix: NAT per AZ, route table per AZ
├── Single AZ deployment (saves cost, kills availability)
│   Fix: always multi-AZ for production
├── No health checks on ALB (unhealthy instances stay in rotation)
│   Fix: /health endpoint, mark unhealthy → remove from LB
├── Database in same AZ as all compute (correlated failure)
│   Fix: Multi-AZ RDS
└── No circuit breakers (one slow service cascades to all)
    Fix: implement circuit breakers (Resilience4j, Envoy)
```

## Key Interview Points

1. "Multi-AZ is baseline for production. Single AZ only for dev/test with accepted risk."
2. "Blast radius thinking: design so any single failure is contained and automatically recovered."
3. "NAT Gateway per AZ (not shared) - most common HA mistake."
4. "Health checks everywhere: ALB, Route53, ECS, ASG. Unhealthy = auto-replaced."
5. "Circuit breakers prevent cascade: if service-B is slow, service-A stops calling and returns fallback."
