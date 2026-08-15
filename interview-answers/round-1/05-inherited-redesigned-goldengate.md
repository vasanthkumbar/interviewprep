# Question: "Tell me about a time you inherited a problem and redesigned it"

**Also answers:**
- "How do you improve reliability / reduce blast radius?"
- "Give me an example of scaling infrastructure"
- "How do you handle high availability?"
- "How do you remove single points of failure?"
- "How do you handle data replication at enterprise scale?"

---

## QUICK RECAP (Glance Before Interview)

```
├── Inherited: 1 hub, 16 targets, single AZ, no HA, EBS, manual click-ops, scripts
├── Risks: one failure = all 16 stop, can't rebuild (not codified), hours undetected
├── Redesigned: 5 hubs, FSX shared storage, multi-AZ HA, auto-failover, DR with Commvault
├── Codified: entire platform in Terraform (was click-ops)
├── Observability: OEM + Dynatrace + PagerDuty (replaced cron scripts)
├── Result: 0 undetected failures, <60s failover, DR tested, rebuildable from code
└── Theme: "Inherited fragile SPOF, architected enterprise-grade replication platform"
```

---

## 5-MINUTE ANSWER

> "When I joined, GoldenGate was already running - but it was a risk nobody had assessed. Let me walk you through what I inherited and what I turned it into.
>
> **What I inherited.** One single GoldenGate hub. One EC2 instance. Running all extracts and all 16 replicats. Trail files stored locally on EBS attached to that one instance. Monitoring: a cron script checking process status every 5 minutes, writing to a log file nobody read. Single AZ. No standby. No HA. And crucially - all manually provisioned. Click-ops in the console. No Terraform. No code. If that instance died, nobody could rebuild it because nobody documented how it was built.
>
> **The risk.** If that one instance goes down - hardware failure, AZ outage, EBS corruption, anything - ALL 16 replications stop simultaneously. Full blast radius. Downstream impact: 16 targets go stale. Reporting wrong. Analytics working with old data. Databricks pipeline stops receiving. Nobody KNOWS until a business user says 'my report looks off' - hours later. Recovery: try to restart the instance, hope trail files aren't corrupted, re-baseline if they are. A day's work per target. And if the instance is unrecoverable? Nobody can rebuild it from scratch because it was never codified.
>
> I raised this as an architecture risk to the Director. Got approval to redesign.
>
> **Phase 1: Shared storage and distributed hubs.**
>
> First problem: why is everything on one hub? Because trail files were on local EBS. EBS is single-attach - can't share across instances. Extract writes trail files, replicat reads them - had to be on the same instance.
>
> My fix: moved trail files from EBS to FSX. High throughput, shared across multiple instances simultaneously, multi-AZ by design. Now trail files live on shared storage any hub can access.
>
> With shared storage, I distributed the workload: 5 GoldenGate hubs instead of 1. Redistributed 16 replicats across them - roughly 3 per hub. Extracts write to FSX. Any replicat on any hub reads from FSX. If one hub is overloaded, I move replicats to another - just re-point to the same trail file location. No re-baseline. No downtime.
>
> Blast radius reduced: one hub fails, 3 replicats affected - not 16. And because of shared storage, I restart those replicats on another hub immediately.
>
> **Phase 2: Codified in Terraform.**
>
> None of this existed as code when I joined. I codified the entire GoldenGate platform in Terraform: hubs, security groups, FSX file system, mount targets, IAM roles, CloudWatch alarms - everything. Now: `terraform apply` rebuilds the full platform from scratch. Repeatable, version-controlled, peer-reviewed. If a hub dies, I don't click through the console to rebuild it. I run Terraform. Consistent every time.
>
> Also introduced drift detection: weekly Terraform plan runs against production. If someone changed something manually (click-ops habit from the old days), the plan flags it. We either codify the change or revert it. No more undocumented manual changes.
>
> **Phase 3: High availability - multi-AZ with automatic failover.**
>
> Five hubs solved scale but not HA. Each hub was still single instance. I designed active-passive HA for each hub. Two instances per hub: primary in AZ-A, standby in AZ-B. Both mount the same FSX file system. GoldenGate deployment files - config, parameter files, checkpoints - all on FSX. Shared between primary and standby.
>
> How failover works: primary goes down. Standby detects it via health check. Standby starts GoldenGate processes. Because deployments and trail files are on shared storage, standby picks up EXACTLY where primary left off. Checkpoint files tell it the last applied position. Continues from there. No data loss. No re-baseline. Automatic. Under 60 seconds.
>
> I tested this: killed the primary during active replication. Standby picked up in under 60 seconds. Downstream saw a brief pause, then continued. No lag spike beyond the failover window.
>
> **Phase 4: Cross-region DR.**
>
> For regional disaster recovery: FSX backed up via Commvault to the DR region. Trail files, deployment configs, checkpoint files - all replicated cross-region daily. In the DR region: pilot light. Instances don't run (no cost), but AMIs are current, Terraform is ready, and the Commvault backup is there.
>
> If we lose the primary region entirely: restore FSX from Commvault backup in DR, run Terraform to spin up hubs, GoldenGate picks up from last checkpoint position. RTO: under 2 hours for the replication layer. We tested this: restored in DR, validated replicats resumed from correct position, downstream received data. Not just HA within a region - actual cross-region DR.
>
> **Phase 5: Enterprise observability.**
>
> Replaced cron scripts entirely. Deployed OEM with GoldenGate Management Pack: extract lag, replicat lag, trail backlog, process state. Set thresholds: lag >60 seconds = warning, >5 minutes = critical, process error = immediate alert.
>
> Added Dynatrace dashboards: throughput per hub, lag trend over 24 hours, FSX I/O, end-to-end data freshness per target. PagerDuty integration: P3 to Slack, P2 pages on-call DBA, P1 pages me. Every alert has a runbook.
>
> **Phase 6: Version upgrade.**
>
> The version we were running was old - missing features for proper monitoring APIs and improved conflict detection. Planned upgrade: tested in non-prod with production-volume replay, validated trail format compatibility, coordinated maintenance window, upgraded hub by hub (not all at once - if hub 1 fails, other 4 still running). Phased, reversible.
>
> **Phase 7: Ninja team.**
>
> Cross-trained 4 engineers across GoldenGate internals, infrastructure, database, and networking. Before: a replication failure at 2AM meant calling the one GoldenGate specialist. Now: any ninja team member can triage and resolve across the full stack. P1 response doesn't depend on one person. Reduced MTTR by 60%.
>
> **The result.** From: 1 hub, no HA, no DR, no monitoring, click-ops, hours to detect, days to recover, single-person dependency. To: 5 hubs across AZs, automatic failover under 60 seconds, cross-region DR tested and ready, Terraform-rebuildable, real-time monitoring with alerting, cross-trained team. Zero undetected failures since deployment. Data freshness SLA of 5 minutes - met 99.9% of the time. And the architecture scales: need more targets? Add a hub, point at FSX. No redesign needed.
>
> This is what I mean by platform engineering versus just keeping things running. I didn't just fix the immediate problem - I built a platform that's resilient, observable, codified, and ready for growth."

---

## STRUCTURE TO REMEMBER

```
1. INHERITED: 1 hub, 16 targets, EBS, single AZ, click-ops, scripts, one-person dependency
2. RISK: one failure = all 16 stop, can't rebuild, hours undetected
3. PHASE 1: EBS→FSX, 1→5 hubs, distributed workload (blast radius reduced)
4. PHASE 2: TERRAFORM (codified everything, drift detection, repeatable)
5. PHASE 3: multi-AZ HA per hub (auto-failover <60s, shared checkpoints on FSX)
6. PHASE 4: cross-region DR (Commvault backup to DR, pilot light, RTO <2hrs, tested)
7. PHASE 5: OEM + Dynatrace + PagerDuty (replaced cron scripts, runbooks)
8. PHASE 6: version upgrade (phased, hub by hub, reversible)
9. PHASE 7: ninja team (4 engineers cross-trained, MTTR -60%)
10. RESULT: 0 failures, <60s failover, DR ready, terraform-rebuildable, 99.9% SLA, scales
```

---

## FOLLOW-UP Q&A

```
"Why FSX and not EFS?"
→ "Throughput. GoldenGate trail files are sequential write-heavy. FSX gives 
   consistent high throughput regardless of file size. EFS throughput scales 
   with storage size - we'd over-provision. FSX: predictable performance."

"Why Commvault for backup and not AWS Backup?"
→ "Company standard. Commvault was already in place for enterprise backup 
   across all workloads. Using the same tool means: same retention policies, 
   same management console, same team manages it. No new tool to maintain. 
   Cross-region replication built-in to Commvault."

"How does automatic failover work without data loss?"
→ "Checkpoint files on FSX (shared). GoldenGate writes: 'applied up to this 
   position in trail.' Standby reads same checkpoint. Starts from exactly that 
   position. No replayed twice, none skipped. Trail file is source of truth."

"How did you handle the Terraform migration?"
→ "Imported existing resources into Terraform state. Didn't recreate - that 
   would mean downtime. terraform import for each resource, validate plan 
   shows no changes, then manage from code going forward. Took a week to 
   fully codify. After that: drift detection catches any manual change."

"What if FSX goes down?"
→ "FSX is multi-AZ by default. Single AZ failure doesn't affect it. Full FSX 
   failure: Commvault backup in DR region. Restore and resume. Tested quarterly."

"How did you test DR?"
→ "Quarterly test: restored Commvault backup to DR region, ran Terraform to spin 
   up hubs, started GoldenGate, validated replicats resumed from correct checkpoint. 
   Measured RTO: under 2 hours. Documented results. Presented to Director."
```
