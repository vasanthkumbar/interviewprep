# TAD-001: Enterprise Multi-Account Landing Zone

| Field | Value |
|-------|-------|
| **Document ID** | TAD-001 |
| **Title** | Enterprise AWS Multi-Account Landing Zone |
| **Author** | Principal Platform Architect, Infrastructure Design Services |
| **Status** | Draft → Under Review → Approved |
| **Version** | 1.0 |
| **Date** | 2026-07-30 |
| **Reviewers** | CTO Office, Security Architecture, SRE, Network Engineering |
| **Classification** | Internal - Confidential |

---

## 1. Overview & Context

### 1.1 Purpose

This TAD defines the end-to-end infrastructure architecture for a greenfield enterprise AWS landing zone. The organization is a global fintech processing payments in 200+ countries, requiring PCI-DSS and HIPAA compliance, with plans to onboard 50+ application teams and deploy an enterprise AI developer platform.

### 1.2 Business Drivers

| Driver | Requirement |
|--------|-------------|
| Security & Compliance | PCI-DSS Level 1, HIPAA for health data, SOC2 Type II |
| Scale | 200+ AWS accounts, 50+ application teams, 4 regions |
| Acquisition Integration | Recently acquired fintech startup (25 accounts) to be integrated |
| AI Platform | Enterprise-wide Claude Code + Bedrock deployment for 5000 developers |
| Cost Visibility | Per-application, per-team cost attribution |
| Operational Excellence | Zero-touch account vending, automated compliance |

### 1.3 Scope

**In Scope:**
- AWS Organization structure and OU hierarchy
- Service Control Policies (guardrails)
- Centralized networking (Transit Gateway, IPAM, DNS)
- Account vending automation (AFT)
- Centralized logging and security tooling
- Cross-account access patterns
- Multi-region deployment model

**Out of Scope:**
- Application-level architecture (covered in per-app TADs)
- CI/CD pipeline design (covered in TAD-003)
- AI platform architecture (covered in TAD-002)

---

## 2. Requirements

### 2.1 Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-01 | New AWS accounts provisioned within 30 minutes with full baseline | Must |
| FR-02 | All accounts connected to corporate network via Transit Gateway | Must |
| FR-03 | Centralized logging for all accounts (CloudTrail, VPC Flow Logs, Config) | Must |
| FR-04 | SSO access for all teams via IAM Identity Center | Must |
| FR-05 | Cost attribution per application, team, and environment | Must |
| FR-06 | Cross-account CI/CD deployment capability | Must |
| FR-07 | Shared container registry (ECR) accessible from all accounts | Should |
| FR-08 | DNS resolution between all accounts and on-premises | Must |

### 2.2 Non-Functional Requirements

| ID | Requirement | Target |
|----|-------------|--------|
| NFR-01 | Account vending time | < 30 minutes |
| NFR-02 | Landing zone availability | 99.99% |
| NFR-03 | Cross-account latency (same region) | < 2ms via TGW |
| NFR-04 | Log delivery latency | < 5 minutes to central Log Archive |
| NFR-05 | Security finding detection | < 15 minutes (GuardDuty) |
| NFR-06 | Compliance drift detection | < 1 hour (Config) |
| NFR-07 | Maximum accounts supported | 500+ |

### 2.3 Constraints

| Constraint | Impact |
|------------|--------|
| Approved AWS regions: us-east-1, us-west-2, eu-west-1, eu-central-1 | SCP enforced, no exceptions without legal DPA review |
| PCI workloads must be network-isolated from non-PCI | Separate OUs, TGW route tables, no cross-traffic |
| Management account: no workloads, no human access except break-glass | Reduces attack surface of most privileged account |
| All infrastructure managed via IaC (Terraform) | No console-only changes in production |
| Data must not leave geographic boundary without approval | Impacts cross-region replication design |

---

## 3. Current State

### 3.1 Parent Company
- Existing AWS Organization with 120 accounts under Control Tower
- Well-governed with SCPs, centralized logging
- Transit Gateway hub-and-spoke in us-east-1

### 3.2 Acquired Startup
- 25 standalone AWS accounts (no Organization)
- No centralized logging, inconsistent security
- 3 accounts processing HIPAA health data
- VPC CIDR conflicts between accounts
- Root users without MFA

### 3.3 Current State Architecture

```
┌─────────────────────────────────────┐     ┌──────────────────────────┐
│ Parent Company (Governed)            │     │ Startup (Ungoverned)      │
│                                     │     │                          │
│ • 120 accounts in Control Tower     │     │ • 25 standalone accounts │
│ • Centralized logging               │     │ • No org, no SCPs        │
│ • TGW hub-and-spoke (us-east-1)    │     │ • Overlapping CIDRs      │
│ • SSO configured                    │     │ • No MFA on root users   │
│ • PCI workloads (no HIPAA)          │     │ • HIPAA data (3 accounts)│
└─────────────────────────────────────┘     └──────────────────────────┘
```

---

## 4. Target State Architecture

### 4.1 Organization Structure

```
Management Account (billing only)
│
├── OU: Security
│   ├── Account: Log Archive (immutable centralized logs)
│   ├── Account: Security Tooling (GuardDuty, SecurityHub delegated admin)
│   └── Account: Audit (cross-account read-only investigation)
│
├── OU: Infrastructure
│   ├── Account: Network Hub (Transit Gateway, IPAM, DNS, Direct Connect)
│   ├── Account: Shared Services (ECR, CI/CD artifacts, common tools)
│   └── Account: Identity (IAM Identity Center, directory sync)
│
├── OU: Workloads - PCI
│   ├── OU: PCI-Production
│   │   ├── Account: tokenization-prod
│   │   ├── Account: card-processing-prod
│   │   └── Account: settlement-prod
│   └── OU: PCI-NonProd
│       ├── Account: tokenization-dev
│       └── Account: card-processing-dev
│
├── OU: Workloads - HIPAA
│   ├── OU: HIPAA-Production
│   │   ├── Account: health-data-prod-1
│   │   ├── Account: health-data-prod-2
│   │   └── Account: health-data-prod-3
│   └── OU: HIPAA-NonProd
│       └── Account: health-data-dev
│
├── OU: Workloads - Standard
│   ├── OU: Standard-Production
│   │   ├── Account: loyalty-prod
│   │   ├── Account: analytics-prod
│   │   ├── Account: ai-platform-prod
│   │   └── ... (one per application)
│   └── OU: Standard-NonProd
│       ├── Account: loyalty-dev
│       ├── Account: analytics-dev
│       └── ...
│
├── OU: Acquired-Fintech (transitional - progressive compliance)
│   ├── OU: Fintech-Prod
│   └── OU: Fintech-NonProd
│
├── OU: Sandbox (aggressive spend limits, no prod data)
│
└── OU: Suspended (decommissioned accounts, deny-all SCP)
```

### 4.2 Logical Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         ENTERPRISE LANDING ZONE                               │
│                                                                               │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌──────────────┐   │
│  │   Security   │   │   Infra     │   │  Workloads  │   │   Sandbox    │   │
│  │             │   │             │   │             │   │              │   │
│  │ Log Archive │   │ Network Hub │   │ PCI Prod    │   │ Experiments  │   │
│  │ SecTooling  │   │ Shared Svcs │   │ HIPAA Prod  │   │ (isolated)   │   │
│  │ Audit       │   │ Identity    │   │ Std Prod    │   │              │   │
│  └──────┬──────┘   └──────┬──────┘   └──────┬──────┘   └──────────────┘   │
│         │                  │                  │                               │
│         └──────────────────┼──────────────────┘                               │
│                            │                                                   │
│                   ┌────────┴────────┐                                         │
│                   │ Transit Gateway  │                                         │
│                   │ (Network Hub)    │                                         │
│                   └────────┬────────┘                                         │
│                            │                                                   │
│                   ┌────────┴────────┐                                         │
│                   │ Direct Connect   │                                         │
│                   └────────┬────────┘                                         │
│                            │                                                   │
└────────────────────────────┼───────────────────────────────────────────────────┘
                             │
                    ┌────────┴────────┐
                    │  On-Premises DC  │
                    └─────────────────┘
```

---

## 5. Network Architecture

### 5.1 Transit Gateway Design

```
┌─────────────────────────────────────────────────────────────────┐
│                    Transit Gateway (Network Hub)                  │
│                                                                   │
│  Route Tables:                                                    │
│  ┌──────────────────┐  ┌──────────────────┐  ┌───────────────┐ │
│  │ RT: Standard     │  │ RT: PCI          │  │ RT: HIPAA     │ │
│  │                  │  │                  │  │               │ │
│  │ Routes to:       │  │ Routes to:       │  │ Routes to:    │ │
│  │ • All std VPCs   │  │ • PCI VPCs only  │  │ • HIPAA only  │ │
│  │ • Shared Svcs    │  │ • Shared Svcs    │  │ • Shared Svcs │ │
│  │ • On-premises    │  │ • PCI on-prem    │  │ • HIPAA enclave│
│  │ • Internet (NAT) │  │ • NO internet    │  │ • NO internet │ │
│  │ • NO PCI VPCs    │  │ • NO std VPCs    │  │ • NO std/PCI  │ │
│  │ • NO HIPAA VPCs  │  │ • NO HIPAA VPCs  │  │               │ │
│  └──────────────────┘  └──────────────────┘  └───────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

**Design rationale:** PCI, HIPAA, and Standard workloads are network-isolated at the TGW route table level. Even if application-level controls fail, network routing prevents cross-boundary traffic.

### 5.2 IPAM Strategy

```
IPAM Scope: Organization-wide
│
├── Pool: us-east-1 (10.1.0.0/16)
│   ├── PCI: 10.1.0.0/18 (allocates /22 per account)
│   ├── HIPAA: 10.1.64.0/18
│   ├── Standard-Prod: 10.1.128.0/18 (allocates /20 per account)
│   └── Standard-NonProd: 10.1.192.0/18 (allocates /22)
│
├── Pool: us-west-2 (10.2.0.0/16) [DR region]
│   └── (mirrors us-east-1 structure)
│
├── Pool: eu-west-1 (10.3.0.0/16)
│   └── (EU workloads)
│
├── Pool: eu-central-1 (10.4.0.0/16)
│   └── (EU workloads)
│
└── Reserved: 172.16.0.0/12 (on-premises, excluded from allocation)
```

### 5.3 DNS Architecture

```
Network Hub Account:
├── Route53 Private Hosted Zones:
│   ├── internal.company.com (shared via RAM to all accounts)
│   └── aws.internal.company.com
│
├── Route53 Resolver:
│   ├── Inbound Endpoint: on-prem DNS → resolves AWS private zones
│   └── Outbound Endpoint: AWS → forwards corp.company.com to on-prem DNS
│
└── Resolver Rules (shared via RAM):
    ├── corp.company.com → on-prem DNS servers
    ├── legacy.internal → on-prem DNS servers
    └── All other → default VPC resolver
```

### 5.4 VPC Standard Template

Every workload account receives this VPC baseline:

```
VPC (CIDR from IPAM)
├── Private Subnets (workloads - 3 AZs)
│   ├── private-a (/24)
│   ├── private-b (/24)
│   └── private-c (/24)
│
├── Data Subnets (databases - 3 AZs, more restrictive NACLs)
│   ├── data-a (/26)
│   ├── data-b (/26)
│   └── data-c (/26)
│
├── TGW Subnets (Transit Gateway attachment - 3 AZs)
│   ├── tgw-a (/28)
│   ├── tgw-b (/28)
│   └── tgw-c (/28)
│
├── NO public subnets (all internet traffic via centralized NAT/proxy)
│
├── Route Tables:
│   ├── Private RT: 0.0.0.0/0 → TGW, 10.0.0.0/8 → TGW
│   └── Data RT: only 10.0.0.0/8 → TGW (no internet route)
│
└── VPC Endpoints:
    ├── S3 (gateway)
    ├── DynamoDB (gateway)
    ├── ECR (interface)
    ├── Logs (interface)
    ├── SSM/SSMMessages (interface)
    └── STS (interface)
```

---

## 6. Security Architecture

### 6.1 SCP Strategy

| SCP | Attached To | Purpose |
|-----|-------------|---------|
| Region Restriction | Root | Only approved regions (us-east-1, us-west-2, eu-west-1, eu-central-1) |
| Protect Security Services | Root | Deny disabling GuardDuty, SecurityHub, Config, CloudTrail |
| Deny Leave Org | Root | Prevent accounts from leaving |
| Deny Public S3 | Root | Block public bucket access |
| Deny Expensive Instances | Non-Prod OUs | Allow-list of instance types |
| Deny Internet-Facing | PCI + HIPAA OUs | No IGW, no public IPs, no public ELBs |
| Encryption Mandatory | PCI + HIPAA OUs | Deny unencrypted EBS, RDS, S3 |
| Service Restriction | HIPAA OU | Only HIPAA-eligible AWS services allowed |
| Deny All | Suspended OU | Complete lockdown |

### 6.2 IAM Architecture

```
IAM Identity Center (SSO):
├── Permission Sets:
│   ├── AdministratorAccess → Platform team (prod + non-prod)
│   ├── PowerUserAccess → Dev teams (non-prod only)
│   ├── ReadOnlyAccess → All teams (read-only to prod)
│   ├── SecurityAudit → Security team (all accounts)
│   └── BillingAccess → Finance team (management account only)
│
├── Groups (synced from corporate directory):
│   ├── platform-admins → AdministratorAccess on Infra accounts
│   ├── payments-team → PowerUser on payments-dev, ReadOnly on payments-prod
│   ├── security-ops → SecurityAudit on all accounts
│   └── ...
│
Cross-Account Service Roles:
├── DeploymentRole (in every prod account)
│   └── Trusted by: Shared Services CI/CD pipeline role only
├── SecurityAuditRole (in every account)
│   └── Trusted by: Audit account + MFA required
├── BreakGlassRole (in every account)
│   └── Trusted by: Audit account + MFA + max 1hr session
└── OrganizationAccountAccessRole (in every account)
    └── Trusted by: Management account (bootstrap only)
```

### 6.3 Encryption Strategy

| Data Type | Encryption | Key Management |
|-----------|-----------|----------------|
| EBS volumes | AES-256 (mandatory via SCP) | Account-level default CMK |
| S3 objects | SSE-KMS (bucket policy enforced) | Per-application CMK |
| RDS databases | AES-256 (mandatory via SCP) | Per-database CMK |
| Secrets | Secrets Manager | Auto-rotation enabled |
| Cross-account data sharing | Re-encrypt with shared CMK | Shared Services KMS key |
| CloudTrail logs | KMS | Log Archive CMK (deny delete) |

### 6.4 Centralized Security Tooling

```
Security Tooling Account (Delegated Administrator):
├── GuardDuty: All accounts enrolled, findings aggregated
├── Security Hub: AWS Foundational Security, PCI-DSS, CIS standards
├── IAM Access Analyzer: Organization-level, detects external access
├── Config Aggregator: Compliance status across all accounts
├── Firewall Manager: Centralized WAF rules for internet-facing apps
└── Detective: Investigation graphs for security incidents

Event Flow:
  Any Account → GuardDuty Finding → EventBridge → Security Account
  → SNS → PagerDuty (Critical)
  → Lambda → Auto-remediation (Medium)
  → S3 → Long-term analysis (Low)
```

---

## 7. Resiliency & DR

### 7.1 Landing Zone HA

| Component | HA Strategy | RPO | RTO |
|-----------|-------------|-----|-----|
| Transit Gateway | Multi-AZ by default | N/A | Automatic |
| Direct Connect | Dual connections, 2 locations | 0 | < 1 min failover |
| DNS (Route53) | Global anycast, 100% SLA | N/A | N/A |
| Control Tower | Single-region (us-east-1) | N/A | AWS-managed |
| Log Archive | S3 cross-region replication | < 15 min | < 1 hr |
| IAM/SSO | Global service | N/A | N/A |

### 7.2 Multi-Region Strategy

```
Primary: us-east-1 (all workloads)
DR: us-west-2 (pilot light for critical workloads)
EU: eu-west-1 (EU data residency requirements)

                us-east-1                    us-west-2 (DR)
         ┌─────────────────────┐      ┌─────────────────────┐
         │ TGW (primary)       │      │ TGW (DR)            │
         │ All prod workloads  │      │ Pilot light         │
         │ Full infra          │─────→│ DB replicas         │
         │                     │ TGW  │ AMIs copied         │
         │                     │Peering│ Infra pre-deployed  │
         └─────────────────────┘      └─────────────────────┘
```

### 7.3 Failure Scenarios

| Failure | Impact | Recovery |
|---------|--------|----------|
| Single AZ failure | Workloads in other AZs unaffected | Automatic (multi-AZ) |
| TGW failure | Highly unlikely (managed, multi-AZ) | AWS auto-recovers |
| Direct Connect failure | Failover to second DX or VPN backup | < 1 minute |
| Full region failure | DR region activated | RTO: 4 hours for critical apps |
| Management account compromise | SCPs continue (they're in Org, not in the account) | Isolate, forensics, recover |

---

## 8. Deployment Architecture

### 8.1 Account Vending Pipeline (AFT)

```
Git Repo: aft-account-request
│
├── new-account.tf pushed
│       ↓
├── CodePipeline triggers
│       ↓
├── Step Functions orchestrate:
│   ├── 1. Create account (Organizations API)
│   ├── 2. Place in target OU (SCPs apply immediately)
│   ├── 3. Wait for account ready
│   ├── 4. Apply global customizations:
│   │   ├── Enable default EBS encryption
│   │   ├── S3 Block Public Access (account level)
│   │   ├── IAM password policy
│   │   └── SSO permission set assignment
│   ├── 5. Apply account-type customizations:
│   │   ├── VPC from IPAM (region-appropriate pool)
│   │   ├── TGW attachment (correct route table)
│   │   ├── DNS resolver rules (RAM shared)
│   │   ├── VPC endpoints
│   │   └── Baseline security groups
│   ├── 6. Register in CMDB
│   ├── 7. Create Jira project
│   └── 8. Notify team via Slack
│       ↓
├── Account ready (< 30 minutes)
```

### 8.2 Landing Zone Updates

```
Infrastructure changes follow:
├── PR to terraform repo
├── Plan output reviewed
├── Merge triggers pipeline
├── Changes applied to management/infra accounts
├── StackSets propagate baseline changes to all accounts
└── Drift detection confirms compliance
```

---

## 9. Observability

### 9.1 Centralized Logging Architecture

```
Any Workload Account                    Log Archive Account
┌─────────────────────┐               ┌──────────────────────────┐
│                     │               │                          │
│ CloudTrail (org)────┼──────────────→│ S3: cloudtrail-logs/     │
│ Config (org)────────┼──────────────→│ S3: config-snapshots/    │
│ VPC Flow Logs───────┼──────────────→│ S3: vpc-flow-logs/       │
│ Application Logs────┼──→ CloudWatch │                          │
│                     │    Logs       │ Cross-Region Replication  │
└─────────────────────┘    │          │ → us-west-2 (DR copy)    │
                           ↓          │                          │
                    CloudWatch Logs    │ Lifecycle: Glacier after │
                    (per-account,      │ 90 days, delete 7 years  │
                     cross-account     └──────────────────────────┘
                     subscription)
```

### 9.2 Security Monitoring

| Signal | Source | Alert Threshold | Response |
|--------|--------|----------------|----------|
| GuardDuty Critical | All accounts | Any critical finding | PagerDuty → immediate response |
| Root user login | CloudTrail | Any root login event | SNS → security team |
| SCP change | CloudTrail | Any SCP modification | SNS → architecture team |
| Failed AssumeRole (spike) | CloudTrail | > 100 failures in 5 min | Auto-investigate |
| Unencrypted resource | Config | Any non-compliant resource | Auto-remediate + notify |

---

## 10. Cost Estimate

### 10.1 Landing Zone Infrastructure (Monthly)

| Component | Unit Cost | Quantity | Monthly Cost |
|-----------|-----------|----------|-------------|
| Transit Gateway attachments | $0.05/hr × 730hr | 50 accounts | $1,825 |
| TGW data processing | $0.02/GB | ~5TB estimated | $100 |
| VPC endpoints (interface) | $0.01/hr × 730hr | 6 per account × 50 | $2,190 |
| Direct Connect (2 × 10Gbps) | $2.25/hr × 730hr | 2 connections | $3,285 |
| Route53 hosted zones | $0.50/zone | 5 zones | $3 |
| CloudTrail (org trail) | $2.00/100K events | ~10M events/month | $200 |
| Config rules | $0.001/evaluation | ~5M evals/month | $5,000 |
| GuardDuty | Usage-based | Estimated | $1,500 |
| S3 (log storage) | $0.023/GB | ~10TB/month | $230 |
| Control Tower | Free | - | $0 |
| **Total Landing Zone Infra** | | | **~$14,333/month** |

### 10.2 Cost Optimization Levers

- VPC endpoints: consolidate in shared VPC where possible (VPC sharing pattern)
- TGW: combine low-traffic accounts into shared VPCs to reduce attachments
- Config: use conformance packs instead of per-rule for cost efficiency
- Logs: lifecycle to Glacier after 90 days (7-year retention for compliance)

---

## 11. Risks & Mitigations

| # | Risk | Likelihood | Impact | Mitigation |
|---|------|-----------|--------|------------|
| R1 | SCP misconfiguration causes production outage | Medium | High | Canary account testing, staged rollout, break-glass role |
| R2 | Acquired startup accounts have undiscovered security issues | High | High | Immediate audit (Day 1), progressive compliance, isolated OU |
| R3 | CIDR exhaustion as accounts scale beyond 200 | Low | Medium | IPAM pool planning with 60% headroom, /16 per region |
| R4 | Transit Gateway becomes single point of failure | Very Low | Critical | TGW is AWS-managed multi-AZ; add TGW peering for multi-region |
| R5 | Account vending pipeline failure blocks new projects | Low | Medium | Manual break-glass process documented, pipeline HA |
| R6 | Cost overrun in sandbox/non-prod accounts | Medium | Low | Budget alarms + auto-stop Lambda for sandbox |
| R7 | Compliance drift due to manual changes | Medium | High | Config auto-remediation, SCP prevention, drift detection alerts |

---

## 12. Decision Log

| # | Decision | Options Considered | Choice | Rationale |
|---|----------|-------------------|--------|-----------|
| D1 | Account strategy | Per-team vs per-app | Per-app (prod), per-team (dev) | Cleaner blast radius, native cost attribution |
| D2 | Networking model | VPC peering vs TGW vs VPC sharing | TGW (primary) + VPC sharing (high-traffic clusters) | TGW scales to 5000 attachments; VPC sharing for latency-sensitive |
| D3 | IP management | Manual spreadsheet vs IPAM | IPAM | Eliminates human error, auto-allocation, audit trail |
| D4 | Account vending | Service Catalog vs AFT | AFT (Terraform) | IaC-first culture, complex customizations, Git audit trail |
| D5 | PCI/HIPAA isolation | Separate VPCs (same TGW RT) vs separate TGW route tables | Separate TGW route tables | Network-level isolation even if app-level controls fail |
| D6 | SCP strategy | Allow-list vs deny-list | Deny-list (with exceptions for specific OUs) | More practical at scale, less brittle |
| D7 | Startup integration | Recreate accounts vs enroll existing | Enroll existing (phased) | Less disruption, keeps account history, faster |
| D8 | Logging retention | 1 year vs 7 years | 7 years (PCI requirement) with Glacier tiering | Compliance mandates long retention; Glacier reduces cost |
| D9 | DNS model | Per-account hosted zones vs centralized | Centralized in Network Hub (shared via RAM) | Consistent resolution, single management point |
| D10 | Break-glass access | Shared admin password vs MFA-protected role | MFA-protected role with CloudTrail alerting | Auditable, time-limited, auto-expires |

---

## 13. Approvals

| Role | Name | Status | Date |
|------|------|--------|------|
| Security Architecture | [Name] | ☐ Pending | |
| Network Engineering | [Name] | ☐ Pending | |
| SRE Lead | [Name] | ☐ Pending | |
| CTO Office | [Name] | ☐ Pending | |
| Compliance (PCI QSA) | [Name] | ☐ Pending | |
| Compliance (HIPAA) | [Name] | ☐ Pending | |
| Finance (cost approval) | [Name] | ☐ Pending | |

---

## Appendix A: SCP Policy Definitions

See [Module D - Topic 24: AWS Organizations](../module-d-multi-account-enterprise/24-aws-organizations/README.md) for full SCP JSON definitions.

## Appendix B: Account Baseline Specification

See [Module D - Topic 25: Control Tower & Landing Zones](../module-d-multi-account-enterprise/25-control-tower-landing-zones/README.md) for AFT customization details.

## Appendix C: Cross-Account Access Matrix

See [Module D - Topic 26: Cross-Account Access](../module-d-multi-account-enterprise/26-cross-account-access/README.md) for role assumption patterns and RAM sharing.
