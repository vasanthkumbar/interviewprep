# S3 - Scenarios

## Scenario 1: S3 Bucket Found Publicly Accessible
> "Security scan found a bucket with public read. Contains internal documentation. Immediate response?"

**Answer:** (1) IMMEDIATE: enable Block Public Access on the bucket (aws s3api put-public-access-block --bucket BUCKET --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true). (2) Check: was data accessed? (S3 access logs + CloudTrail data events). (3) Account-level: enable Block Public Access at ACCOUNT level. (4) Prevention: SCP denying removal of Block Public Access + Config rule detecting public buckets. (5) Scan all accounts: run this check org-wide immediately.

## Scenario 2: S3 Cross-Region Replication Lag Increasing
> "CRR from us-east-1 to us-west-2. Replication lag growing from minutes to hours."

**Answer:** Common causes: (1) Large objects take longer (multi-GB files). (2) High PUT rate exceeding replication throughput. (3) KMS throttling (if source encrypted, KMS Decrypt + Encrypt for each object). Fix: (1) S3 Replication Time Control (RTC): 99.99% replicated within 15 minutes (paid feature). (2) For KMS: request quota increase on KMS API calls. (3) Monitor: S3 ReplicationLatency metric in CloudWatch. (4) Accept: CRR is async. For RPO requirements, S3 RTC gives SLA-backed guarantee.

## Scenario 3: S3 Request Rate Performance
> "Application writes 10,000 objects/second to S3. Getting 503 SlowDown errors."

**Answer:** S3 scales automatically but has per-prefix limits (3,500 PUT/s per prefix). If all objects in one prefix (/data/2026/07/31/xxx): hitting limit. Fix: distribute across prefixes. Add random prefix: /data/{hash}/2026/07/31/ → spreads across partitions. Or: /data/{uuid}/xxx. S3 auto-scales per prefix in minutes but initial burst = 503s. Prevention: design key structure for distribution from day one.

## Scenario 4: S3 Lifecycle Policy Not Transitioning Objects
> "Configured lifecycle: transition to Glacier after 90 days. Objects older than 90 days still in Standard."

**Answer:** Check: (1) Lifecycle rule status: is it Enabled? (2) Filter: does it match the objects? (prefix, tag filter). (3) Minimum size: objects < 128KB are NOT transitioned (cost-ineffective). (4) Versioning: lifecycle applies to current version by default (non-current versions need separate rule). (5) Time: lifecycle runs daily but not instant. Can take 24-48 hours to process all objects. (6) If bucket has millions of objects: first lifecycle run takes days.

## Scenario 5: Data Exfiltration Prevention for S3
> "How to ensure data can't be copied from company S3 to attacker-controlled bucket?"

**Answer:** Multiple layers: (1) VPC endpoint policy: restrict to company-owned buckets only (arn:aws:s3:::company-*). (2) SCP: deny s3:PutObject to buckets NOT in organization. (3) IAM: never grant s3:* (scope to specific bucket ARNs). (4) Bucket policy: deny PutObject from outside org (condition: aws:PrincipalOrgID). (5) Macie: alert if sensitive data found in unexpected locations. (6) CloudTrail data events: monitor all S3 API calls for suspicious patterns. Defense in depth: even if one layer bypassed, others catch it.
