# KMS & Encryption - Scenarios

## Scenario 1: Cross-Account Encrypted Snapshot Sharing
> "Need to share encrypted EBS snapshot from Account A to Account B."

**Answer:** Can't share snapshots encrypted with default aws/ebs key (not shareable). Steps: (1) Re-encrypt snapshot with Customer-Managed Key (CMK). (2) Update CMK key policy: grant Account B kms:Decrypt + kms:DescribeKey. (3) Share snapshot with Account B (modify snapshot permissions). (4) Account B copies snapshot (re-encrypts with their own CMK during copy). Key point: aws/ebs key can't cross accounts. Must use CMK for any cross-account encryption.

## Scenario 2: KMS Key Deletion Accidentally Initiated
> "Someone scheduled a CMK for deletion (7-day waiting period). It encrypts production data."

**Answer:** (1) IMMEDIATE: cancel deletion: `aws kms cancel-key-deletion --key-id KEY_ID`. (2) Re-enable the key (it's in Disabled state after cancellation). (3) Investigate: who scheduled? (CloudTrail: ScheduleKeyDeletion event). (4) Prevention: SCP denying kms:ScheduleKeyDeletion except from specific admin role. (5) If past 7 days and key deleted: DATA IS UNRECOVERABLE. All data encrypted with that key is permanently lost. This is why key deletion prevention (SCP + alarm) is critical.

## Scenario 3: KMS Throttling During Peak
> "Application getting KMS ThrottlingException during peak hours. 10,000 Decrypt calls/second."

**Answer:** KMS has quota: 5,500-30,000 requests/sec depending on region. At 10K/sec you may hit it. Fix: (1) Data key caching: generate data key, cache it locally, reuse for multiple encrypts/decrypts (don't call KMS per-object). AWS Encryption SDK has built-in caching. (2) Request quota increase. (3) Spread across multiple CMKs (each has independent quota). (4) Reduce calls: encrypt at higher level (one KMS call for a batch, not per-record). Most apps calling KMS per-request is a design problem - use envelope encryption with caching.

## Scenario 4: Ensuring All Data At Rest Is Encrypted
> "Auditor asks: prove ALL data at rest is encrypted in your organization."

**Answer:** Evidence: (1) SCP: deny ec2:CreateVolume if ec2:Encrypted=false. Deny rds:CreateDBInstance if rds:StorageEncrypted=false. (2) Account default: EBS encryption enabled at account level (all new volumes auto-encrypted). (3) S3: bucket policy denying PutObject without server-side encryption header. (4) Config rules: encrypted-volumes, rds-storage-encrypted, s3-bucket-server-side-encryption-enabled. (5) Config conformance pack score: "100% of encryption rules passing." Evidence is structural (SCP prevents) + detective (Config confirms).

## Scenario 5: Rotating KMS Key Without Disrupting Applications
> "Compliance requires annual key rotation. Will this break applications?"

**Answer:** No disruption. KMS key rotation: (1) Enable automatic rotation (yearly). (2) AWS generates new key material (new backing key). (3) Old key material KEPT (old ciphertext still decryptable). (4) New encryptions use new material automatically. (5) Applications don't change (same key ID/ARN, KMS handles which material to use). (6) No re-encryption needed (old data uses old material, new data uses new). Key insight: rotation rotates the MATERIAL, not the key ID. Apps reference key ID (unchanged). Completely transparent.
