# EBS & Storage - Scenarios

## Scenario 1: Database IOPS Insufficient - Queries Slowing Down
> "RDS on gp2 200GB volume. Performance degrades during peak. CloudWatch shows read IOPS at limit."

**Answer:** gp2 IOPS = 3 × GB = 600 IOPS for 200GB. Clearly insufficient for database peak. Options: (1) Migrate to gp3: set IOPS to 6000 (independent of size), cheaper than gp2. (2) If need guaranteed: io2 with provisioned IOPS (up to 64K). (3) Quick win: increase volume size to get more gp2 IOPS (gp2 only). Recommendation: gp3 with 6000 IOPS (20% cheaper than gp2 + better performance).

## Scenario 2: EBS Snapshot Cross-Region for DR
> "Need automated daily snapshots copied to DR region."

**Answer:** AWS Backup: create backup plan → daily snapshot → cross-region copy to us-west-2. Retention: 30 days in primary, 7 days in DR. Alternative: DLM (Data Lifecycle Manager) policies. Key: snapshots are incremental (only changed blocks copied). First copy is large, subsequent are small. Encrypt with CMK (cross-region copy re-encrypts with DR region's key). Cost: $0.05/GB/month stored + $0.02/GB transferred.

## Scenario 3: Instance Store Data Lost After Stop/Start
> "Team stored ML training data on instance store NVMe. Stopped instance overnight (cost saving). Data gone."

**Answer:** Instance store is EPHEMERAL. Data lost on: stop, terminate, hardware failure. Only survives: reboot. This is expected behavior, not a bug. Fix: (1) Store important data on EBS (persists through stop). (2) Use S3 for training data (cheap, durable, accessible from any instance). (3) If need NVMe speed: copy from S3 to instance store at launch, process, copy results back. (4) Prevent: team education + naming convention (instance store = scratch only).

## Scenario 4: EBS Volume Stuck in "Optimizing" After Type Change
> "Changed volume from gp2 to io2. Status shows 'optimizing' for 3 hours. Performance?"

**Answer:** Modification takes time (proportional to volume size). During optimization: volume IS usable but may not yet deliver full new performance. For critical workloads: create new volume with desired type → restore from snapshot → attach. Faster than modifying in-place for large volumes. Timeline: typically 6+ hours for 1TB+ volumes. No data risk during optimization.

## Scenario 5: Multi-Attach EBS for Clustered Database
> "Running cluster database (Oracle RAC equivalent). Need shared storage across instances."

**Answer:** EBS Multi-Attach: io2 volumes only, up to 16 instances in same AZ. Requirement: application must handle concurrent writes (cluster-aware filesystem like GFS2, OCFS2). NOT for: randomly attaching to multiple instances (data corruption without cluster filesystem). Alternative: EFS (NFS, any instance can mount, but higher latency). For most: consider Aurora or managed DB instead of building shared-storage clusters on EC2.
