# Migration Stories (Interview-Defensible)

---

## Story 1: HP NonStop to AWS

### Your Role
Infrastructure + database + platform. Partner handled COBOL → Java conversion.

### Narrative

> "I led infrastructure and database for migrating HP NonStop to AWS. Specialist partner converted COBOL/TAL → Java microservices. My role: designed target AWS architecture, migrated database layer, prepared the platform (EKS, CI/CD, monitoring), and coordinated cutover."

### What You Did

```
1. Target Architecture (TAD):
   ├── EKS for new Java microservices
   ├── Aurora PostgreSQL (replacing Enscribe/SQL-MP)
   ├── Amazon MQ/SQS (replacing Pathway transaction handling)
   ├── Multi-AZ + Multi-region DR
   └── TGW, DX for hybrid during transition

2. Database Migration:
   ├── Custom ETL (NonStop doesn't support DMS)
   ├── Extract from NonStop → flat files → S3 → Aurora PostgreSQL
   ├── Validation: row counts + business logic checks
   ├── Delta sync: incremental until cutover
   └── HA: Aurora Multi-AZ + Global Database

3. Platform Preparation:
   ├── EKS cluster deployed and configured
   ├── Helm charts (with partner for deployment specs)
   ├── CI/CD: Jenkins pipeline for partner's container images
   ├── Networking, security, monitoring
   └── Load testing: validated volume handling

4. Cutover:
   ├── Parallel run (both systems running, data synced)
   ├── Gradual traffic shift (10% → 50% → 100%)
   ├── Fallback ready (revert traffic to NonStop)
   └── Decommission after 30 days stable
```

### One-Liner
> "The partner built the car. I built the road, the garage, and the fuel station."

---

## Story 2: Oracle on EC2 → Aurora PostgreSQL

### Your Role
End-to-end ownership: schema, data, app changes, cutover, decommission.

### Narrative

> "I migrated a 2TB Oracle production database to Aurora PostgreSQL. End-to-end: schema conversion (SCT + manual rewrites), coordinated app changes across 10 services, DMS continuous replication for 2 weeks, cut over in 30-minute window with zero data loss. Oracle license eliminated, 60% cost reduction."

### What You Did

```
1. Assessment:
   ├── SCT report: 85% auto-convertible, 15% manual
   ├── 12 stored procedures with Oracle-specific features
   └── App scan: which services use Oracle-specific SQL

2. Schema Conversion:
   ├── SCT: auto-converted 85%
   ├── Manual: CONNECT BY → WITH RECURSIVE, SYS_REFCURSOR → RETURNS TABLE
   ├── Packages → individual functions (PostgreSQL has no packages)
   └── Flyway: all changes versioned in Git

3. Application Changes (10 apps):
   ├── NVL → COALESCE, SYSDATE → CURRENT_TIMESTAMP
   ├── ROWNUM → LIMIT, DECODE → CASE WHEN, (+) → LEFT JOIN
   ├── Hibernate: OracleDialect → PostgreSQLDialect
   └── 4 weeks parallel across teams

4. Data Migration (DMS):
   ├── Full load: 2TB, ~6 hours
   ├── CDC: ongoing replication (< 5 sec lag)
   ├── Validation: row counts + checksums hourly
   └── 2 weeks parallel run

5. Cutover (30 min window, 2AM):
   ├── Stop writes → DMS catches up → validate → switch config → start apps
   ├── Fallback: DMS reverse replication ready
   └── Never needed. Clean cutover.

6. Result:
   ├── $200K/year → $80K/year (60% reduction)
   ├── Gained: auto-scaling, managed backups, Global Database DR
   └── Oracle license cancelled
```

### Hardest Part
> "Stored procedures. CONNECT BY hierarchical queries, cursor handling, package state. SCT handles tables but PL/SQL → PL/pgSQL edge cases needed manual rewrite. 12 procedures took 2 of the 3 weeks."

---

## How Both Fit Together (Full Picture)

```
"I've done migrations at different layers:

Layer 1 - Infrastructure: landing zones, TGW, DX, security (300+ accounts)
Layer 2 - Database: Oracle → Aurora PostgreSQL (full ownership, end-to-end)
Layer 3 - Platform: EKS, CI/CD, monitoring (where apps land)
Layer 4 - Application: partnered with specialists (NonStop COBOL → Java)

I'm strongest on 1-3. For code conversion, I partner with specialists
and ensure the platform is ready to receive what they build."
```

---

## Defensive Q&A

```
Q: "How did you handle Oracle licensing?"
A: "BYOL on EC2 initially. Long-term: Aurora PostgreSQL (no license). 60% cost reduction."

Q: "Data consistency during cutover?"
A: "DMS continuous replication. 2 weeks parallel. Hourly validation (row counts + checksums).
    Read from new, write to old initially. Final cutover: 30-min window."

Q: "What if cutover failed?"
A: "DMS reverse replication ready. DNS revert: 60 seconds. App config: one variable flip.
    Never burned bridges until 2 weeks validated."

Q: "PCI data handling?"
A: "Dedicated account, encrypted (KMS), data redaction migrated, Wiz scanning,
    separate TGW route table. 5 layers of isolation."

Q: "What didn't move to cloud?"
A: "IBM MQ (apps call via DX). Some Oracle RAC (Phase 2). Mainframe (no path yet).
    Designed for permanent hybrid. DX stays forever."

Q: "NonStop - why didn't you convert the code yourself?"
A: "COBOL/TAL → Java is a specialized skill requiring specific tooling. 
    The partner has automated conversion tools + 20 years COBOL expertise.
    My value: everything EXCEPT the code conversion. The platform it lands on."
```

---

## Numbers (From Resume)

```
├── 300+ accounts governed
├── 99.99% uptime
├── P1/P2 incidents reduced 90%
├── $300K+ annual savings
├── Oracle licensing cut 60%
├── Provisioning accelerated 50%
├── RPO <5 min, RTO <15 min
├── 100+ escalations resolved, 99.5% CSAT
└── All defensible (on your CV)
```
