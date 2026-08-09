# Cloud Migration - Complete Practical Workflow (Day 1 to End)

---

## Pre-Programme (Before Day 1)

```
├── Business case approved (leadership signed off budget)
├── Programme manager assigned (owns timeline, budget, stakeholders)
├── You (architect) appointed as technical lead
├── Timeline agreed: 12 months
├── Budget allocated: infrastructure + people + tooling
├── Vendor engaged if needed (DX provider, consulting partner)
└── Kick-off meeting: everyone knows what we're doing and why
```

---

## Phase 1: Discovery & Planning (Week 1-4)

```
WEEK 1-2: UNDERSTAND WHAT EXISTS

├── Application discovery:
│   ├── What apps? List them all.
│   ├── Dependencies: what talks to what?
│   ├── Tools: AWS Migration Hub, interviews, network data
│   └── Output: dependency map
│
├── Infrastructure audit:
│   ├── Servers? OS? Specs?
│   ├── Storage: SAN? NAS? How much?
│   ├── Network: IP ranges, firewalls, LBs, DNS
│   ├── Databases: Oracle? SQL Server? Size? Version?
│   ├── Middleware: MQ? WebSphere?
│   └── Licensing: BYOL possible?
│
├── Compliance requirements:
│   ├── PCI? PII? GDPR? SOX?
│   ├── Data residency?
│   └── Encryption requirements?
│
├── Current cost baseline:
│   ├── What does on-prem cost today?
│   └── Needed for ROI comparison

WEEK 3-4: PLAN AND DESIGN

├── Migration strategy per app (6 Rs):
│   ├── Rehost, Replatform, Refactor, Retire, Retain, Repurchase
│   └── Decision per application
│
├── Prioritisation / sequencing:
│   ├── What migrates FIRST?
│   ├── Dependency groups (move together)
│   ├── Wave plan: Wave 1, Wave 2, etc.
│   └── Critical path
│
├── Write the TAD:
│   ├── Target state architecture
│   ├── Migration approach per workload
│   ├── Security design
│   ├── DR design
│   ├── Observability
│   ├── Cost estimate
│   └── Review with security, compliance, programme board
│
├── Get TAD APPROVED:
│   ├── Architecture Review Board
│   ├── Security team
│   ├── Compliance
│   └── Finance
│
├── Procure Direct Connect:
│   ├── Takes 4-8 WEEKS to provision (long lead!)
│   ├── Order NOW even if not needed until month 3
│   ├── Choose: co-location or partner
│   └── This is often the longest lead-time item
```

---

## Phase 2: Foundation Build - Landing Zone (Week 4-8)

```
WEEK 4-5: AWS ORGANIZATIONS + ACCOUNTS

├── Create management account
├── Enable Control Tower (or custom with Terraform)
├── OU structure:
│   ├── Security OU (log archive, security tooling)
│   ├── Infrastructure OU (network hub, shared services)
│   ├── Workloads-PCI-Prod OU
│   ├── Workloads-PCI-NonProd OU
│   ├── Workloads-Prod OU
│   ├── Workloads-NonProd OU
│   └── Sandbox OU
├── Core accounts:
│   ├── Log Archive
│   ├── Security Tooling
│   ├── Network Hub
│   ├── Shared Services
│   └── Workload accounts
├── SCPs:
│   ├── Deny regions outside approved
│   ├── Deny public S3
│   ├── Deny disabling CloudTrail/Config
│   ├── Deny root user actions
│   ├── Deny leaving org
│   └── Deny IAM users (SSO only)
├── Account vending automation:
│   └── Request → provisioned with baseline in 30 min

WEEK 5-6: IDENTITY & ACCESS

├── IAM Identity Center (SSO):
│   ├── Connect to Entra ID / Okta (SAML/SCIM)
│   ├── Map AD groups → permission sets
│   ├── MFA enforced
│   └── Temporary credentials only
├── Service roles + permission boundaries

WEEK 6-8: NETWORKING

├── Network Hub:
│   ├── Transit Gateway:
│   │   ├── Create in network hub, share via RAM
│   │   ├── Route tables: PCI, Non-PCI, Shared, Egress
│   │   └── Attachments per VPC
│   ├── Direct Connect:
│   │   ├── Lands in network hub
│   │   ├── DX Gateway → TGW
│   │   ├── BGP routing configured
│   │   ├── Redundancy (2 DX or DX + VPN backup)
│   │   └── Test: on-prem ↔ AWS connectivity
│   ├── DNS:
│   │   ├── Route53 private hosted zones
│   │   ├── Resolver inbound + outbound
│   │   └── Hybrid DNS working
│   ├── Egress / Inspection:
│   │   ├── Inspection VPC: Network Firewall + NAT
│   │   ├── All internet traffic routes through here
│   │   ├── Domain allowlist filtering
│   │   └── TGW default route → inspection VPC
│   └── VPC Endpoints:
│       ├── S3 gateway (free)
│       └── Interface: ECR, Logs, STS, Secrets Manager
│
├── Workload VPCs:
│   ├── IPAM assigns CIDR (no conflicts)
│   ├── Standard layout: 3 private, 3 public subnets
│   └── TGW attachment
│
├── VALIDATE CONNECTIVITY:
│   ├── On-prem → AWS over DX? ✅
│   ├── AWS → on-prem DNS + reachability? ✅
│   ├── VPC to VPC via TGW? ✅
│   └── Egress through inspection? ✅
```

---

## Phase 3: Platform Build (Week 8-12)

```
WEEK 8-9: COMPUTE PLATFORM

├── EKS (if containerising):
│   ├── Cluster, node groups across 3 AZs
│   ├── VPC CNI, IRSA, namespaces, quotas
│   └── Add-ons: CoreDNS, LB controller, External Secrets
├── OR EC2 (if lift-shift):
│   ├── Launch templates, ASG, IMDSv2
│   └── Systems Manager for access
├── Load Balancing:
│   ├── ALB, ACM cert, WAF, path-based routing
│   └── Health checks

WEEK 9-10: CI/CD PLATFORM

├── Jenkins:
│   ├── On EKS in shared services account
│   ├── Shared library (standardised stages)
│   ├── Credentials via Secrets Manager
│   └── Dynamic agents
├── Git (Bitbucket/GitHub):
│   ├── Repos, branch strategy, PR reviews
│   └── Pipeline triggers on merge
├── Container Registry (ECR):
│   ├── Cross-account pull, image scanning
│   └── Lifecycle policies

WEEK 10-12: DATABASE & STORAGE

├── Database target:
│   ├── RDS/Aurora OR Oracle on EC2 (BYOL)
│   ├── Multi-AZ, encrypted (KMS), automated backups
│   └── Parameter tuning
├── Replication:
│   ├── GoldenGate / DMS: on-prem → AWS (continuous)
│   ├── Validate: row counts, checksums hourly
│   ├── Measure lag (target < 5 seconds)
│   └── Run 2+ weeks before cutover
├── Storage:
│   └── S3 (encrypted, versioned), EFS, EBS gp3

WEEK 10-12: OBSERVABILITY

├── Logging: CloudWatch, centralised to Log Archive
├── Monitoring: CloudWatch + Dynatrace/Datadog APM
├── Alerting: PagerDuty, thresholds, runbooks
├── Security: GuardDuty, Security Hub, Config rules
└── Baseline metrics BEFORE migration
```

---

## Phase 4: Testing (Week 12-16)

```
WEEK 12-14: FUNCTIONAL TESTING
├── Deploy to non-prod, smoke test, regression, integration
├── Connectivity: app→DB, app→on-prem services via DX, external users
└── Fix issues

WEEK 14-15: PERFORMANCE TESTING
├── Load test: simulate production volume
├── Compare vs on-prem baseline
├── Tune: instances, indexes, connection pools
└── Re-test until SLA met

WEEK 15-16: DR & FAILOVER
├── Multi-AZ failover test
├── Rollback test (can we go back to on-prem?)
├── DX failover to VPN backup
└── Document actual recovery times

WEEK 15-16: SECURITY & COMPLIANCE
├── Penetration test
├── PCI ASV scan
├── Compliance review with auditor
├── Fix findings, get sign-off
```

---

## Phase 5: Cutover (Week 16-18)

```
WEEK 16-17: CUTOVER REHEARSAL
├── Practice on weekend (no real traffic switch)
├── Execute entire runbook step by step
├── Measure: how long each step takes
├── Fix runbook issues
└── Team knows exactly what to do on real night

WEEK 17-18: ACTUAL CUTOVER

├── Schedule: low-traffic window (Sunday 2AM)
├── War room: all leads on bridge call
│
├── RUNBOOK:
│   ├── T-60min: final validation
│   ├── T-30min: go/no-go decision (YOU make this call)
│   ├── T-0: stop writes on on-prem (maintenance mode)
│   ├── T+5min: replication catches up (lag → 0)
│   ├── T+10min: validate consistency (checksums)
│   ├── T+15min: switch config → AWS DB
│   ├── T+15min: switch DNS → AWS ALB
│   ├── T+20min: start app, health checks green
│   ├── T+25min: smoke test
│   ├── T+30min: open to users
│   ├── T+60min: declare SUCCESS or ROLLBACK
│
├── ROLLBACK CRITERIA (pre-defined):
│   ├── Error rate > 5% for 5 min → rollback
│   ├── Data inconsistency → rollback
│   ├── Core functionality broken → rollback
│   └── Rollback window: 4 hours
```

---

## Phase 6: Post-Migration (Week 18-24)

```
WEEK 18-20: HYPERCARE
├── First 2 weeks: heightened monitoring
├── On-call extended hours
├── Daily metric review vs baseline
├── Keep on-prem running read-only (safety net 2-4 weeks)

WEEK 20-22: DECOMMISSION ON-PREM
├── Confirm: no traffic to on-prem
├── Final backup (archive)
├── Terminate servers / return hardware
├── Cancel licences
├── Update CMDB

WEEK 22-24: OPTIMISE + PHASE 2
├── Right-sizing (downsize over-provisioned)
├── Savings Plans (commit to steady-state)
├── Cost baseline vs projected
├── Lessons learned
├── Phase 2 roadmap:
│   ├── Oracle EC2 → Aurora PostgreSQL
│   ├── Next wave of migrations
│   ├── DR cross-region setup
│   └── Further modernisation
└── Present to leadership
```

---

## Visual Timeline

```
MONTH:  1    2    3    4    5    6    7    8    9    10   11   12
        |    |    |    |    |    |    |    |    |    |    |    |
PHASE:  [DISCOVERY]
             [FOUNDATION / LANDING ZONE]
                       [PLATFORM BUILD]
                                 [TESTING]
                                           [CUTOVER]
                                                [HYPERCARE]
                                                     [DECOMM+OPTIMIZE]

DX:     [ORDER]...........[DELIVERED]
        (long lead time!)

PARALLEL TRACKS:
├── App team: refactoring code (months 2-8)
├── You: building platform (months 2-6)
├── DBA: replication + testing (months 4-8)
├── Testing: starts month 5, continuous
└── Cutover: month 9-10 (with rehearsals)
```

---

## Who Does What - Ownership Matrix

```
| Activity                            | YOU (Architect)      | Your Team      | App Team   | Security  | Network   | DBA       | Programme Mgr |
|-------------------------------------|----------------------|----------------|------------|-----------|-----------|-----------|---------------|
| TAD / Architecture Design           | OWN + WRITE          | -              | Review     | Review    | Review    | Review    | -             |
| OU / Account Structure              | DESIGN               | IMPLEMENT      | -          | Review    | -         | -         | -             |
| SCP Policies                        | DEFINE               | IMPLEMENT      | -          | APPROVE   | -         | -         | -             |
| Account Vending                     | DESIGN               | BUILD          | -          | Review    | -         | -         | -             |
| SSO / IAM Identity Center           | DESIGN               | IMPLEMENT      | -          | APPROVE   | -         | -         | -             |
| IAM Roles / Boundaries              | DESIGN               | IMPLEMENT      | Consume    | APPROVE   | -         | -         | -             |
| VPC Design                          | DESIGN               | IMPLEMENT      | -          | Review    | Review    | -         | -             |
| Transit Gateway                     | DESIGN               | IMPLEMENT      | -          | Review    | Review    | -         | -             |
| Direct Connect                      | SPECIFY REQUIREMENTS | CONFIGURE AWS  | -          | -         | ON-PREM   | -         | -             |
| DNS (Hybrid)                        | DESIGN               | IMPLEMENT AWS  | -          | -         | ON-PREM   | -         | -             |
| Network Firewall / Inspection       | DESIGN               | IMPLEMENT      | -          | APPROVE   | Review    | -         | -             |
| EKS Cluster                         | DESIGN               | BUILD          | Consume    | Review    | -         | -         | -             |
| Helm / Deployment Standards         | DEFINE PATTERNS      | BUILD LIBRARY  | USE        | -         | -         | -         | -             |
| Application Code                    | -                    | -              | OWN        | Review    | -         | -         | -             |
| Jenkins / CI-CD                     | DESIGN               | BUILD          | USE        | Review    | -         | -         | -             |
| Database Target (RDS/EC2)           | DESIGN + DECIDE      | BUILD INFRA    | -          | Review    | -         | CONFIGURE | -             |
| GoldenGate Replication              | DESIGN + OVERSEE     | AWS side       | -          | -         | -         | IMPLEMENT | -             |
| Cutover Runbook                     | WRITE + OWN          | EXECUTE        | EXECUTE    | Monitor   | EXECUTE   | EXECUTE   | COORDINATE    |
| Go/No-Go Decision                   | MAKE THE CALL        | -              | Input      | Input     | Input     | Input     | Facilitate    |
| Rollback Decision                   | MAKE THE CALL        | Execute        | Execute    | -         | -         | Execute   | Communicate   |
| ALB / WAF / ACM                     | DESIGN               | IMPLEMENT      | -          | APPROVE   | -         | -         | -             |
| Monitoring / Alerting               | DEFINE               | IMPLEMENT      | App metrics| -         | -         | DB metrics| -             |
| Penetration Test                    | COORDINATE           | -              | Fix        | OWN       | -         | -         | -             |
| PCI Compliance Review               | PRESENT ARCHITECTURE | -              | Present app| COORDINATE| -         | -         | -             |
| Performance Testing                 | DEFINE SLAs          | INFRA TUNING   | RUN TESTS  | -         | -         | DB TUNING | -             |
| Cost Optimization                   | DESIGN + REVIEW      | IMPLEMENT      | -          | -         | -         | -         | TRACK         |
| Decommission On-Prem                | APPROVE              | -              | Confirm    | Confirm   | EXECUTE   | Confirm   | COORDINATE    |
| Leadership Presentations            | PRESENT TECH         | -              | -          | -         | -         | -         | PRESENT STATUS|
| Weekly Status                       | TECHNICAL UPDATE     | -              | App update | -         | -         | -         | OWN           |
```

---

## Your Claim Language

```
"I DESIGNED":
├── Landing zone, OUs, SCPs, account structure
├── Network architecture (TGW, VPCs, IPAM, inspection, DX requirements)
├── Database migration strategy
├── EKS platform design
├── CI/CD architecture
├── Observability strategy
├── DR design
├── Security posture
└── TAD (all of the above)

"I LED / OVERSAW":
├── Cutover (runbook, go/no-go call)
├── Database replication (DBA executed, you designed)
├── Testing strategy (defined criteria, teams executed)
├── Security review (presented, addressed findings)
└── PCI compliance (presented to auditor)

"I DECIDED":
├── PCI segregation (pushed back, escalated, won)
├── TGW over VPC peering (scaling)
├── Oracle EC2 over RDS (pragmatic, timeline)
├── Abort first cutover (DX bandwidth, safety)
├── Tooling choices (Dynatrace, PagerDuty, Jenkins)
└── EKS over EC2 for platform

"I COORDINATED WITH":
├── App team (platform for their services)
├── Security team (they approve, you present)
├── Network team (on-prem changes, DX physical)
├── DBA (strategy yours, execution theirs)
├── Vendor (DX provisioning)
├── Programme manager (timeline, status)
└── Finance (cost estimates, budget)

"I DON'T CLAIM":
├── Writing application code
├── Physical DX installation
├── On-prem firewall changes
├── Running penetration tests
├── Day-to-day GoldenGate troubleshooting
├── Budget management
└── Business stakeholder comms
```
