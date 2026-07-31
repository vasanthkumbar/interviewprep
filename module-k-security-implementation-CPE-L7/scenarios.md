# Security Implementation - Scenarios

## Scenario 1: Implement Zero-Trust for Landing Zone
> "CTO says 'implement zero-trust.' What does that actually mean in practice for your AWS landing zone?"

**Answer:** Zero-trust = verify everything, trust nothing, even internal. Implementation: (1) Network: no flat networks. TGW segmentation. Network Firewall inspects east-west. No public subnets. VPC endpoints for AWS services. (2) Identity: no long-lived credentials. SSO only. Short sessions. MFA everywhere. IRSA for pods. (3) Data: encrypt at rest (SCP enforced) + in transit (TLS/mTLS). (4) Access: least privilege IAM. Permission boundaries. Every API call authenticated + authorized. (5) Monitoring: CloudTrail everything. Access Analyzer for unintended access. GuardDuty for anomalies. Zero-trust isn't a product. It's a set of principles applied across all layers.

## Scenario 2: Compliance Audit - Prove Encryption Everywhere
> "Auditor says: show me evidence that ALL data at rest is encrypted across your 200 accounts."

**Answer:** (1) Preventive: SCP denying unencrypted resource creation (EBS, RDS, S3). Show the SCP JSON. (2) Detective: Config rules (encrypted-volumes, rds-storage-encrypted, s3-bucket-server-side-encryption-enabled). Show conformance pack dashboard: 100% compliant. (3) Account default: EBS encryption enabled at account level (screenshot from all accounts via StackSet report). (4) Timeline: Config shows WHEN each resource became compliant. "No non-compliant resources found in last 12 months." (5) Test: try creating unencrypted volume → SCP denies (demonstrate live if asked).

## Scenario 3: Security Incident - Unauthorized Access Key Found
> "Access key for a service account found in a public GitHub repo. Key has S3 and DynamoDB permissions. Respond."

**Answer:** (1) IMMEDIATE (< 5 min): deactivate the key `aws iam update-access-key --status Inactive`. (2) Create new key for legitimate use (rotate). (3) CloudTrail: search for all API calls made with that key (last 90 days). Were unauthorized actions taken? (4) If data accessed: assess what was read/modified. Determine if breach notification required. (5) Secrets scanning: enable GitHub Advanced Security or pre-commit hooks to prevent future leaks. (6) Longer-term: eliminate access keys entirely. Use IAM roles (no keys to leak). (7) SCP: deny iam:CreateAccessKey (force roles-only). (8) Incident report: timeline, impact, actions taken, prevention measures.

## Scenario 4: GuardDuty Finding - CryptoCurrency Mining
> "GuardDuty finding: 'EC2 instance is communicating with known cryptocurrency mining pools.' What do you do?"

**Answer:** (1) Isolate: change instance's SG to deny-all (outbound AND inbound). Instance is compromised. (2) Preserve: create EBS snapshot (forensics). Don't terminate yet. (3) Investigate: how was it compromised? (exposed port? stolen creds? vulnerable app?). (4) CloudTrail: what API calls from this instance's role? (attacker may have pivoted). (5) VPC Flow Logs: what else did it communicate with? (lateral movement?). (6) Kill: terminate the instance (replace via ASG/IaC). (7) Fix root cause: patch vulnerability, close port, rotate credentials. (8) Prevention: IMDSv2 (prevents SSRF cred theft), restricted SGs, SSM patching, image scanning.

## Scenario 5: Design SCP Framework for New Organization
> "Building SCPs from scratch for a new organization with 100 planned accounts. Design the framework."

**Answer:** Tiered deny-list strategy: 

Root (all accounts): (1) Region restriction (4 approved regions). (2) Deny leave org. (3) Protect security services. (4) Deny S3 Block Public Access removal. (5) Deny root access key creation.

Production OU: (6) Deny untagged resources. (7) Deny unencrypted storage. (8) Deny internet-facing resources (for PCI). 

Non-Prod OU: (9) Deny expensive instances (GPU, x-large). (10) Allow broader services (experimentation OK).

Sandbox OU: (11) Deny everything except approved lightweight services. (12) Hard budget enforcement.

Testing: (13) Test in dedicated OU before applying. (14) Canary account in each OU gets changes first. (15) Break-glass role excluded via condition.

Naming: `scp-{level}-{purpose}` (scp-root-region-restrict, scp-prod-encrypt-mandatory).
Max 5 per OU, 5120 chars each. Be concise.
