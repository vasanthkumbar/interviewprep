# Top Cost Optimization Methods - Theory & Practice

## The Cost Optimization Hierarchy

```
Level 1: Architecture (biggest impact, hardest to change)
├── Right workload on right service (serverless vs always-on)
├── Caching layers (avoid recomputing/refetching)
├── Data tiering (hot/warm/cold storage)
└── Regional placement (avoid cross-region transfer)

Level 2: Commitment (large impact, financial decision)
├── Savings Plans (Compute SP, EC2 Instance SP)
├── Reserved Instances (RDS, ElastiCache, Redshift)
└── Committed throughput (DynamoDB provisioned)

Level 3: Operations (medium impact, continuous)
├── Right-sizing (Compute Optimizer)
├── Scheduling (stop dev/test outside hours)
├── Spot instances (fault-tolerant workloads)
└── Cleanup (unused EBS, old snapshots, idle EIPs)

Level 4: Governance (prevents waste, ongoing)
├── Tagging enforcement
├── Budget alerts
├── SCPs (block expensive resources)
└── Anomaly detection
```

---

## Method 1: Right Service Selection

Match pricing model to traffic pattern:

| Traffic Pattern | Best Model | Example |
|---|---|---|
| Constant 24/7 | EC2/Fargate + Savings Plan | Backend API at steady 100 req/sec |
| Variable (predictable) | Auto-scaling + SP base | Web app with day/night pattern |
| Spiky (unpredictable) | Lambda / Fargate auto-scale | Webhook processor, event-driven |
| Batch (periodic) | Spot instances | ETL, ML training, CI/CD |

---

## Method 2: Savings Plans & Reserved Instances

Trade flexibility for discount. Commit to $X/hour for 1-3 years.

| Type | Flexibility | Discount | Buy When |
|---|---|---|---|
| Reserved Instance | Lowest (type+AZ) | ~72% | Ultra-stable, known workload |
| EC2 Instance SP | Medium (family+region) | ~72% | EC2-heavy, might resize |
| Compute SP | Highest (any compute) | ~66% | Mixed workloads |

Target: 70-80% coverage. Never 100%.

---

## Method 3: Right-Sizing

40% of instances use < 20% CPU average. Downsize = 50% cost reduction with headroom.

```
Enable Compute Optimizer → wait 14 days → review → validate → apply
Savings: typically 20-40% of EC2 spend
Bonus: Graviton (arm64) = additional 20% cheaper
```

---

## Method 4: Data Transfer (Hidden Cost Killer)

| Source of Cost | Rate | Fix |
|---|---|---|
| NAT Gateway processing | $0.045/GB | VPC gateway endpoints for S3/DDB (free) |
| Cross-AZ | $0.01/GB each way | Co-locate services, AZ-aware routing |
| Internet egress | $0.09/GB | CloudFront ($0.01-0.02/GB) |
| Cross-region | $0.02/GB | Minimize replication, compress |

**NAT trap example:** 10TB/month through NAT = $4,500 wasted. S3 endpoint = $0.

---

## Method 5: Storage Tiering

| Tier | Cost/GB | Use |
|---|---|---|
| S3 Standard | $0.023 | Active data |
| S3 IA | $0.0125 | Accessed < 1x/month |
| Glacier Instant | $0.004 | Archive, fast retrieval |
| Glacier Deep | $0.00099 | Compliance (12hr retrieval) |

100TB with lifecycle: $2,300/month → $400/month (83% savings).

---

## Method 6: Scheduling

Dev running 24/7 but used 10hrs/day = 60% waste.
Lambda + EventBridge: start 7am, stop 7pm. Tag-based targeting.

---

## Method 7: Spot

70-90% discount. Use for batch, CI/CD, container workers, ML training.
ASG mixed: on-demand base + Spot for scale-out. Multiple instance types.

---

## Method 8: Centralized Patterns

- Centralized NAT: 50 accounts × 3 NATs ($4,800) → 1 shared NAT VPC ($96)
- Shared VPC endpoints: 30 accounts × 6 endpoints ($1,260) → 1 shared VPC ($42)
- CloudFront: egress $0.09/GB → $0.01-0.02/GB

---

## Summary Table

| Method | Savings | Effort | Risk |
|--------|---------|--------|------|
| Savings Plans/RI | 30-72% committed | Low | Over-commitment |
| Right-sizing | 20-40% compute | Medium | Perf if wrong |
| Scheduling (dev) | 60% dev costs | Low | None |
| VPC endpoints | Eliminates NAT fees | Low | None |
| Storage tiering | 50-80% storage | Low | Retrieval time |
| Spot | 70-90% eligible | Medium | Interruption |
| Graviton | 20% EC2 | Medium | Arm64 compat |
| CloudFront | 50% egress | Low-Med | Cache logic |
| Centralized egress | $3K+/month | High | Latency |
