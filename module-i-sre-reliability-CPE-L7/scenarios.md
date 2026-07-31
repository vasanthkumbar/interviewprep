# SRE & Reliability - Scenarios

## Scenario 1: Error Budget Exhausted Mid-Month
> "SLO is 99.9%. Error budget (43 min/month) consumed by day 15. Team wants to deploy new feature. What do you do?"

**Answer:** Error budget exhausted = freeze deployments. Process: (1) Stop non-critical deploys until budget recovers next month. (2) Only reliability-improving changes allowed (bug fixes, performance improvements). (3) Investigate: what consumed the budget? (incident? gradual degradation?). (4) Fix root cause before resuming feature work. (5) Communicate to product: "we need to invest in reliability this sprint." This is the power of error budgets: they make the feature-vs-reliability trade-off objective, not political.

## Scenario 2: Alert Fatigue - On-Call Gets 200 Alerts/Day
> "On-call engineer gets 200 non-actionable alerts daily. Real issues get lost in noise. Fix this."

**Answer:** (1) Categorize: which alerts led to action in last 30 days? (< 10% probably). (2) Delete/silence non-actionable alerts (CPU > 70% but never causes issues? Remove it). (3) Raise thresholds to actionable levels (alert at 90% not 70%). (4) Composite alarms: alert only when MULTIPLE signals confirm issue (not one blip). (5) Severity levels: page only for P1 (user-impacting). P2 = ticket. P3 = dashboard only. (6) Target: < 5 actionable alerts per on-call shift. If > 10: still too noisy.

## Scenario 3: Postmortem - Same Incident Third Time
> "Same database connection pool exhaustion has caused incidents 3 times in 6 months. Postmortems written each time. Why isn't it fixed?"

**Answer:** Action items not being completed. Root cause of recurrence: (1) Postmortem action items vague ("improve monitoring"). (2) No owner assigned. (3) No deadline. (4) No follow-up review. Fix the process: (1) Action items must be: specific, assigned, deadlined. (2) "Fix connection pool exhaustion" not "improve monitoring." (3) Track in Jira with due date. (4) Postmortem review meeting 2 weeks later: are items done? (5) If not done: escalate. Reliability work gets same priority as features.

## Scenario 4: Toil Consuming 70% of Team's Time
> "Platform team spends 70% of time on manual tasks: provisioning accounts, rotating certificates, restarting failed services. How to reduce?"

**Answer:** (1) Measure: list top 10 manual tasks by frequency × time. (2) Automate highest-impact first: account provisioning → AFT (one-time setup, eliminates weekly manual work). Certificate rotation → ACM (auto-renew, zero touch). Service restarts → auto-healing (ECS auto-replaces, ASG replaces unhealthy). (3) Target: < 50% toil within 3 months. (4) Track: tag tickets as "toil" or "project." Report monthly ratio. (5) Rule: every task done manually 3+ times MUST have automation ticket created.

## Scenario 5: Implementing SLOs for a New Service
> "New API launching. Product asks 'what should the SLO be?' How do you determine it?"

**Answer:** (1) Start with SLIs (what to measure): availability (% non-5xx), latency (p99 < Xms), error rate. (2) Look at user expectations: "how fast do users expect?" (for API: < 200ms p99 reasonable). (3) Look at dependencies: if DB is 99.95%, your API can't promise 99.99% (you depend on it). (4) Start conservative: 99.5% for first month (while you learn actual performance). (5) Tighten after 30 days of data: if actual is 99.95%, set SLO at 99.9% (with buffer). (6) Never set SLO = actual performance (no budget for deployments). (7) Document: SLO published to team + product. Error budget calculated. Alert when budget burn rate too high.
