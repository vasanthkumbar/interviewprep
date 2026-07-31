# Workload Placement Framework

## Decision Criteria

| Factor | Cloud (AWS) | On-Premises | Edge |
|--------|-------------|-------------|------|
| Elasticity needed | ✅ Auto-scale | ❌ Fixed capacity | ❌ Fixed |
| Data residency | Region-specific | Full control | Localized |
| Latency requirement | Regional (2-50ms) | Lowest (0.1-2ms) | Ultra-low (<1ms) |
| Compliance | Shared responsibility | Full control | Varies |
| Capital cost | OpEx (no upfront) | CapEx (buy hardware) | CapEx |
| Modernization state | Cloud-native, containers | Legacy, mainframe | IoT, real-time |

## Placement Decision Tree

```
Does it need elastic scale?
├── YES → Cloud
└── NO:
    Does it have strict data residency (must stay on-prem)?
    ├── YES → On-prem (or specific AWS region if allowed)
    └── NO:
        Is it legacy with no migration path?
        ├── YES → On-prem (until modernized)
        └── NO:
            Does it need ultra-low latency to physical devices?
            ├── YES → Edge (Outposts, Local Zones)
            └── NO → Cloud (default choice)
```

## Enterprise Pattern

```
Typical split:
├── Cloud (AWS): 70% - new apps, elastic workloads, data analytics
├── On-prem: 25% - legacy systems, mainframes, compliance-bound data
└── Edge: 5% - IoT, manufacturing, real-time processing

Connected via:
├── Direct Connect (primary path)
├── VPN (backup)
└── TGW as hub for all connectivity
```

## Key Interview Points

1. "Default to cloud unless there's a specific reason not to. Common reasons: data residency, legacy dependencies, ultra-low latency to physical systems."
2. "Most enterprises are hybrid for 5-10 years. Complete cloud migration is rare. Design for coexistence."
3. "Workload placement is a business + technical decision. Cost, compliance, latency, and team skill all factor."
