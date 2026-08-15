# Question: "Tell me about a data platform you designed"

**Also answers:**
- "How do you handle cross-team integration?"
- "Give me an example of simplifying architecture"
- "How do you modernise legacy systems?"
- "How do you handle PCI data in analytics?"

---

## QUICK RECAP

```
├── Databricks needed Oracle production data for analytics
├── Can't query production directly (performance + PCI)
├── Designed: Oracle → DMS (CDC) → S3 (PCI masked) → Databricks
├── Evolved: removed DMS → Databricks native connector (simpler)
├── Flyway: versioned DB changes in Git, automated across environments
├── MonetDB POC: validated Exadata exit path (8/10 queries faster, fraction of cost)
└── Theme: "build today, simplify when better options emerge, plan next evolution"
```

---

## 5-MINUTE ANSWER

> "This one is about designing a data pipeline that serves the analytics team without impacting production.
>
> **The problem.** Databricks team needed data from production Oracle for analytics and reporting. Their ask: 'give us a read replica or let us query production.' I said no. Production is PCI, processing live transactions. Analytics querying directly introduces: performance risk, security risk, and coupling.
>
> I needed: near real-time data to Databricks, zero production impact, PCI fields masked, maintainable without my involvement daily.
>
> **What I designed: Oracle → DMS → S3 → Databricks.**
>
> DMS in CDC mode - reads Oracle redo logs, captures every change as it happens. Production doesn't know it's being read. Zero performance impact. Data lands in S3 in Parquet format, partitioned by date. Before landing, DMS transformation masks PCI fields - card numbers tokenised, CVVs stripped. What lands in S3 is analytics-safe. Security signed off: PCI data never reaches analytics layer.
>
> Databricks picks up from S3. Delta Lake format. Analytics team builds models, dashboards, reports. Data freshness: within 5 minutes of production. They're self-sufficient.
>
> Networking: all private. DMS in private subnet, S3 via gateway endpoint, Databricks via TGW. No new paths needed.
>
> **Evolution: DMS → Databricks native.**
>
> After 6 months, Databricks released native Oracle CDC connector. I evaluated: same approach (reads redo logs), simpler (removes DMS component), less to maintain, lower cost. Tested in non-prod, ran parallel 2 weeks, validated outputs match, decommissioned DMS.
>
> Three stages became two. Less moving parts. Architecture should get simpler over time, not accumulate complexity.
>
> **Flyway: database change management.**
>
> Related problem: schema changes were manual. Developer emails DBA, DBA runs SQL manually. No version history, no rollback, environments drifting.
>
> Introduced Flyway. Every change: versioned migration file in Git. Pipeline runs against each environment in order. You see: what version each env is at, what changed, who approved. Rollback: new migration that reverses. Automated, auditable. Also unblocked analytics: schema changes now visible to both teams in same Git repo.
>
> **MonetDB POC.**
>
> Oracle Exadata running heavy analytical queries. Expensive hardware + Oracle licensing. POC'd MonetDB - column-oriented, open-source. Tested top 10 expensive queries: 8 of 10 ran faster. Cost: fraction of Exadata.
>
> Presented to Director. Not ready to migrate yet (Oracle-specific SQL dependencies). But path validated. When Oracle dependencies are removed in Phase 2, analytical workload moves to columnar store. POC de-risked that future decision.
>
> **Result.** Analytics self-sufficient: 5-minute freshness, PCI-masked, zero production impact. Architecture simplified over time. DB changes automated via Flyway. Exadata exit validated. The principle: build what's needed today, simplify when better options emerge, always plan the next evolution."

---

## STRUCTURE TO REMEMBER

```
1. PROBLEM: analytics needs Oracle data, can't query production (PCI + performance)
2. DESIGN: Oracle → DMS (CDC, redo logs) → S3 (Parquet, PCI masked) → Databricks
3. KEY: zero production impact, PCI masked before S3, analytics self-service
4. EVOLUTION: DMS removed → Databricks native (simpler, cheaper, less components)
5. FLYWAY: versioned DB changes, Git, automated pipeline, unblocked both teams
6. MONETDB POC: 8/10 queries faster, fraction of cost, path validated for future
7. RESULT: 5-min freshness, PCI safe, simplified, future-proofed
```

---

## FOLLOW-UP Q&A

```
"Why DMS and not GoldenGate?"
→ "GoldenGate for Oracle-to-Oracle. DMS for heterogeneous (Oracle-to-S3). 
   DMS handles Parquet conversion natively. Right tool for each job."

"How did you handle PCI masking?"
→ "DMS transformation rules: card_number tokenised, CVV stripped during 
   CDC stream before S3 write. Analytics never sees raw PCI. Security 
   reviewed masking rules before go-live."

"Why simplify to Databricks native?"
→ "Fewer parts = fewer failures. DMS was extra component to monitor, patch, 
   pay for. Native does same thing with one less hop. Remove components 
   without losing capability: always do it."

"Flyway rollback?"
→ "Never delete history. Write new migration that reverses: V3__undo_change.sql. 
   Full audit trail preserved. Forward-only versioning."

"Did MonetDB go to production?"
→ "Not yet. Blocker: Oracle-specific SQL in app layer. Once Aurora migration 
   removes Oracle dependencies, we revisit. POC de-risked the future decision."
```
