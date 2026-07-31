# Migration Strategies (6 Rs)

## The 6 Rs

| Strategy | What | When | Effort |
|----------|------|------|--------|
| **Rehost** (lift-and-shift) | Move as-is to cloud (VMs → EC2) | Quick migration, minimize changes | Low |
| **Replatform** (lift-and-reshape) | Minor changes (self-managed DB → RDS) | Quick wins without rewrite | Low-Medium |
| **Refactor** (re-architect) | Rewrite for cloud-native (containers, serverless) | Maximum cloud benefit | High |
| **Repurchase** | Replace with SaaS (on-prem CRM → Salesforce) | Commercial software | Medium |
| **Retire** | Turn off (not needed anymore) | Unused systems | None |
| **Retain** | Keep on-prem (not moving now) | Not ready, compliance, dependency | None |

## Migration Waves

```
Wave 1: Quick wins (rehost/replatform)
├── Simple apps with no dependencies
├── Proves the pattern works
├── Builds team confidence
└── 2-4 weeks per app

Wave 2: Core applications (mixed strategy)
├── Apps with dependencies (migrate together)
├── Dependency mapping critical
├── May need database migration (DMS)
└── 4-8 weeks per app group

Wave 3: Complex/legacy (refactor or retain)
├── Mainframes, tightly coupled systems
├── Strangler fig pattern (new features in cloud, old stays)
├── May take 6-12 months per system
└── Some may STAY on-prem permanently (retain)
```

## Key Interview Points

1. "Start with dependency mapping. Can't migrate App-A if it depends on App-B still on-prem."
2. "Rehost for speed. Replatform for quick wins (self-managed DB → RDS). Refactor for long-term benefit."
3. "Not everything moves. Some systems stay on-prem (retain). Some get turned off (retire). Always evaluate."
4. "Strangler fig for legacy: new features in cloud, gradually redirect traffic, old system shrinks."
5. "Migration waves: quick wins first (confidence), core second (dependencies), complex last."
