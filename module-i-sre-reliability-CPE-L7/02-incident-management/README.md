# Incident Management

## Incident Lifecycle

```
1. DETECT: alert fires (CloudWatch, PagerDuty, customer reports)
2. TRIAGE: severity assessment (P1-P4)
3. RESPOND: on-call acknowledges, starts investigation
4. MITIGATE: restore service (rollback, failover, scale up)
5. RESOLVE: root cause fixed permanently
6. REVIEW: blameless post-mortem, action items
```

## Severity Levels

| Level | Impact | Response | Example |
|-------|--------|----------|---------|
| P1/Critical | Service down, revenue impact | Immediate, all-hands | Payments system offline |
| P2/High | Major feature broken, some users affected | 15 min response | Search not working |
| P3/Medium | Minor degradation, workaround exists | Business hours | Slow report generation |
| P4/Low | Cosmetic, no user impact | Next sprint | Dashboard formatting bug |

## Post-Mortem (Blameless)

```
Structure:
├── Summary: what happened, impact, duration
├── Timeline: minute-by-minute events
├── Root cause: the actual technical failure
├── Contributing factors: what made it worse (no monitoring, slow deploy)
├── What went well: things that helped (quick detection, good runbook)
├── Action items: specific, assigned, deadlined
│   ├── Prevent recurrence (fix root cause)
│   ├── Improve detection (better alerts, earlier)
│   └── Improve response (better runbooks, faster rollback)
└── Follow-up: review action items in 2 weeks

Key principle: BLAMELESS. Never "John caused this."
              Instead: "The system allowed this to happen. Fix the system."
```

## Key Interview Points

1. "Detect fast (< 5 min), mitigate fast (< 30 min), fix root cause in post-mortem."
2. "Blameless post-mortems. Fix the SYSTEM not the person. 'Why did the system allow this?'"
3. "Severity drives response: P1 = immediate all-hands. P4 = next sprint."
4. "Action items from post-mortem must be: specific, assigned, deadlined. Not 'be more careful.'"
5. "Mitigation first (restore service), investigation second (why did it happen)."
