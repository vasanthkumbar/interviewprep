# EBS & Storage

## Volume Types

| Type | IOPS | Throughput | Use Case |
|------|------|-----------|----------|
| gp3 | 3,000-16,000 | 125-1,000 MB/s | Default. Most workloads. |
| gp2 | 3,000 burst (3 IOPS/GB) | 250 MB/s | Legacy. Use gp3 instead. |
| io2 | Up to 64,000 | 1,000 MB/s | Databases needing consistent IOPS |
| io2 Block Express | Up to 256,000 | 4,000 MB/s | Largest databases |
| st1 | 500 | 500 MB/s | Throughput (logs, big data) |
| sc1 | 250 | 250 MB/s | Cold storage (infrequently accessed) |

## Key Points

```
gp3 vs gp2: gp3 is cheaper AND better (independent IOPS/throughput config)
io2 for: production databases needing guaranteed IOPS (RDS uses this)
Encryption: ALWAYS enable (use default EBS encryption per account)
Snapshots: point-in-time, incremental, cross-region copy for DR
Multi-attach: io2 only, max 16 instances (for clustered apps)
```

## Interview Points

1. "gp3 default for everything. 20% cheaper than gp2 with better baseline performance."
2. "io2 for production databases needing guaranteed IOPS."
3. "Always encrypt. Enable default EBS encryption at account level."
4. "Instance store is ephemeral - LOST on stop/terminate. Only for scratch data."
