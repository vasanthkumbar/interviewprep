# Disaster Recovery

## Four Strategies (Summary from Module D Topic 27)

| Strategy | RPO | RTO | Cost | Use |
|----------|-----|-----|------|-----|
| Backup & Restore | Hours | Hours | $ | Non-critical |
| Pilot Light | Minutes | 10-30 min | $$ | Business-critical |
| Warm Standby | Seconds | 5-10 min | $$$ | Critical production |
| Active-Active | ~Zero | ~Zero | $$$$ | Payments, trading |

## DR Testing

```
DR that's never tested is NOT DR. It's hope.

Test cadence:
├── Quarterly: full failover drill (Route53 switch, DB promote, validate)
├── Monthly: verify backups are restorable (actually restore and test)
├── Weekly: health check that DR infra is running (automated monitoring)
└── After every change: validate DR pipeline still works

What to test:
├── Can compute scale up in DR? (is the VPC configured correctly?)
├── Can DB promote? (test Aurora failover, DynamoDB Global Table write)
├── Does DNS failover work? (manually fail health check)
├── Is data current? (check replication lag metric)
└── Do applications work end-to-end in DR? (synthetic traffic test)
```

## Runbook (Document These)

```
Failover runbook:
├── Step 1: Confirm failure (not a blip - check from multiple sources)
├── Step 2: Declare incident (notify stakeholders)
├── Step 3: Promote database (Aurora failover command / DynamoDB = nothing)
├── Step 4: Scale compute (update ASG/ECS desired count)
├── Step 5: Verify health (synthetic test against DR)
├── Step 6: Switch traffic (Route53 or Global Accelerator)
├── Step 7: Monitor (watch for issues in DR)
└── Step 8: Communicate (status page, internal channels)

Failback runbook (often forgotten!):
├── Step 1: Confirm primary recovered
├── Step 2: Re-establish replication (DR → primary direction)
├── Step 3: Wait for replication to catch up (lag = 0)
├── Step 4: Switch traffic back to primary
├── Step 5: Re-establish normal replication (primary → DR)
└── Step 6: Post-incident review
```

## Key Interview Points

1. "DR strategy based on RPO/RTO vs cost. Most apps: pilot light. Payment-critical: active-active."
2. "Test quarterly with real failover. Untested DR is just a hope document."
3. "Failback is harder than failover. Always document BOTH runbooks."
4. "Replication lag is your real RPO. Monitor continuously, alert if it spikes."
5. "Pre-build DR network (cheap). Launch compute on failover (saves cost until needed)."
