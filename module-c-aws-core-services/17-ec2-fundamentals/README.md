# EC2 Fundamentals

## Instance Families

| Family | Optimized For | Use Case |
|--------|--------------|----------|
| M (m5, m6i, m7g) | General purpose (balanced) | Web servers, app servers, most workloads |
| C (c5, c6i, c7g) | Compute | Batch, ML inference, gaming, HPC |
| R (r5, r6i, r7g) | Memory | Databases, in-memory cache, analytics |
| T (t3, t3a, t4g) | Burstable | Dev/test, small apps (watch CPU credits!) |
| P/G (p4d, g5) | GPU | ML training, graphics, video encoding |
| I (i3, i4i) | Storage (instance store) | Databases needing local NVMe |
| D (d3) | Dense storage | Data warehouses, distributed file systems |

## Graviton (ARM64) - Know This

```
Graviton instances (suffix 'g': m6g, c7g, r6g, t4g):
├── 20% cheaper than equivalent x86
├── 40% better price-performance
├── Use for: anything that runs on Linux + ARM64
├── Check: application compatibility (most modern apps work)
└── Interview point: "Graviton is my default recommendation for new workloads"
```

## Key Decisions for Interview

| Decision | Guidance |
|----------|----------|
| Instance type | Start M (general). Profile, then specialize (C for CPU, R for memory). |
| Graviton vs x86 | Graviton default. x86 only if app requires it. |
| Burstable (T) vs fixed | T for dev/test/low-traffic. Fixed for production (predictable). |
| Instance store vs EBS | EBS for durability. Instance store for scratch/temp (LOST on stop). |
| Placement groups | Cluster for low latency (HPC). Spread for HA (max 7/AZ). |

## Pricing Models

```
On-demand: pay by hour/second, no commitment. Full flexibility.
Savings Plan: commit $/hr for 1-3 years, 30-72% discount.
Reserved: commit specific type for 1-3 years, up to 72% discount.
Spot: bid on spare capacity, 70-90% discount, can be reclaimed.
```

## IMDSv2 (Security)

```
ALWAYS enforce IMDSv2 (HttpTokens=required):
├── Prevents SSRF attacks from stealing instance credentials
├── Set as account-level default per region
└── Hop limit = 2 for containers (default 1 breaks containers)
```
