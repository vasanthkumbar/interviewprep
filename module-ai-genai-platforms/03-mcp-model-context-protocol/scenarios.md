# 03-mcp-model-context-protocol - Scenarios

_(5 production scenarios for this topic)_

## Scenario 1
> "Design enterprise rollout of this capability to 5000 developers with security, governance, and cost controls."
**Answer:** Centralized gateway pattern. SSO auth, PrivateLink only, guardrails on input/output, per-team cost attribution, tiered access (approval for higher tiers), full audit log to S3.

## Scenario 2
> "Something breaks in production related to this capability. Diagnose and fix."
**Answer:** Check CloudWatch metrics (errors, latency). Check audit logs (what changed). Check guardrails (false positive blocking legitimate use). Rollback recent changes. Communicate to users. Post-mortem.

## Scenario 3
> "Cost overrun or unexpected usage pattern detected."
**Answer:** Anomaly detection alerts. Per-user daily limits. Per-team monthly budgets. Progressive enforcement (warn → throttle → block). Root cause: agent loop, misconfigured automation, or legitimate growth.

## Scenario 4
> "Security concern: sensitive data exposed through this AI capability."
**Answer:** Guardrails PII filter (block/mask). Domain allow-listing. Audit logs showing what was sent. Incident response: revoke access, assess exposure, notify if breach. Prevention: input scanning, code-level filtering, developer training.

## Scenario 5
> "Scale from pilot (50 users) to general availability (5000 users)."
**Answer:** Phase 1: pilot with basic monitoring. Phase 2: add full governance (budgets, guardrails, tiering). Phase 3: self-service onboarding portal. Phase 4: GA with full cost chargeback. Infrastructure: auto-scaling at gateway level, cross-region inference profiles for capacity.
