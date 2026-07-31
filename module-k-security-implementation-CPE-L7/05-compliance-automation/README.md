# Compliance Automation

## AWS Config

```
What it does:
├── Continuously monitors resource configuration
├── Evaluates against rules (is this resource compliant?)
├── Records configuration history (who changed what, when)
├── Auto-remediation (fix non-compliant resources automatically)
└── Conformance packs (bundle of rules for a standard: PCI, CIS)
```

## Common Config Rules

| Rule | What It Checks |
|------|----------------|
| encrypted-volumes | All EBS volumes encrypted |
| s3-bucket-public-read-prohibited | No public S3 buckets |
| iam-root-access-key-check | No root access keys exist |
| rds-storage-encrypted | All RDS encrypted |
| vpc-flow-logs-enabled | Flow logs on all VPCs |
| cloudtrail-enabled | CloudTrail active |
| mfa-enabled-for-iam-console-access | MFA on IAM users |

## Auto-Remediation

```
Non-compliant found → SSM Automation → fixes automatically

Example:
├── Rule: encrypted-volumes (checks EBS encryption)
├── Finding: volume vol-123 is NOT encrypted
├── Remediation: SSM Automation creates encrypted copy, swaps volume
├── Result: compliant within minutes, no human intervention
└── Note: not all resources can be auto-remediated (some need manual review)

Safe auto-remediation:
├── Enable S3 Block Public Access (non-destructive)
├── Enable default EBS encryption (non-destructive)
├── Rotate expired access keys (predictable)
└── Enable VPC Flow Logs (additive)

Unsafe (alert only, don't auto-remediate):
├── Delete unencrypted resources (destructive)
├── Modify security groups (could break apps)
├── Change IAM policies (could lock out users)
```

## Conformance Packs

```
Pre-built rule bundles for compliance standards:
├── AWS Foundational Security Best Practices
├── CIS AWS Foundations Benchmark
├── PCI-DSS Operational Best Practices
├── HIPAA Operational Best Practices
└── Custom (your organization's standards)

Deploy: one conformance pack → applies 50+ rules at once
Across org: CloudFormation StackSets deploys to all accounts
```

## Compliance-as-Code Pipeline

```
Define rules in Git → Pipeline deploys to all accounts → Config evaluates continuously

Policy change:
1. Engineer writes new Config rule (or enables managed rule)
2. PR reviewed by security team
3. Merge → pipeline deploys rule to all accounts
4. Config evaluates: all resources checked
5. Non-compliant: auto-remediate or alert
6. Dashboard: real-time compliance percentage

Evidence for auditors:
├── Config timeline: "this resource has been compliant since X date"
├── Conformance pack score: "95% of PCI rules passing"
├── Remediation history: "auto-fixed 12 non-compliant resources this month"
└── Screenshot/export from Config dashboard
```

## Key Interview Points

1. "Config rules for continuous compliance. Conformance packs for standards (PCI, CIS)."
2. "Auto-remediation for safe fixes (add encryption, block public). Alert-only for destructive."
3. "Compliance-as-code: rules in Git, deployed via pipeline, evaluated continuously."
4. "Config gives audit evidence: compliance timeline per resource. Auditors love this."
5. "Org-wide: StackSets deploys rules to all accounts. Aggregator shows org-wide compliance."
