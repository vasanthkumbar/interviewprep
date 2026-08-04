# Cloud Transformation - Real Enterprise (Not Textbook)

## Day 1 Reality (What You Find)

```
On-prem:
├── 200 servers (Windows 2012, RHEL 7, some RHEL 9)
├── 15 Oracle databases (some RAC, some standalone)
├── VMware vSphere 7 (150 VMs across 4 ESXi hosts)
├── IBM MQ (20+ queue managers)
├── F5 BIG-IP load balancers (complex iRules)
├── NetApp storage (500TB)
├── Palo Alto firewalls (2000+ rules)
├── Active Directory (15,000 users)
└── Some apps: nobody knows how they work

Cloud (early state):
├── Accounts poorly governed
├── VPC peering mess
├── No centralized logging/security
├── DX exists but single connection (no redundancy)
└── Terraform: inconsistent adoption
```

## Approach

### Phase 0: Foundation (Week 1-4)
- Discovery: dependency mapping (Migration Hub + interviews)
- Classify: Tier 1/2/3, retire, retain
- Build landing zone FIRST (accounts, TGW, DX, DNS, inspection, security)
- Never migrate INTO chaos

### Phase 1: Quick Wins (Month 2-3)
- Tier 3 apps (standalone, no dependencies)
- Method: rehost (MGN: VM → EC2) or containerize
- 20-30 easy apps. Build confidence. Prove the pattern.

### Phase 2: Databases & Stateful (Month 3-6)
- Oracle: BYOL on EC2 (short-term) → Aurora PostgreSQL (long-term)
- DMS for continuous replication during cutover
- IBM MQ: often stays on-prem (apps connect via DX)

### Phase 3: Core Applications (Month 4-9)
- Migrate DEPENDENCY GROUPS (not individual apps)
- Revenue-critical: careful, blue/green cutover
- Rollback plan for every step

### Phase 4: Modernize (Month 6-18)
- VM → Container (ECS/EKS)
- Monolith → Microservices (strangler fig)
- Self-managed DB → Managed (RDS/Aurora)
- F5 → ALB/NLB

### What Stays On-Prem (Honest)
- Mainframes, IBM MQ, specialty hardware, some Oracle RAC
- Connected via DX (permanent hybrid)

## Ugly Truths
- Discovery takes 2× longer than expected
- Oracle licensing is a nightmare (check with Oracle before moving)
- People resist change (start with advocates, show quick wins)
- You WILL have incidents during migration (always have rollback)
- It's never "done" (continuous optimization)

## Interview Lines

1. "Landing zone FIRST. Never migrate into chaos."
2. "Migrate dependency groups together, not individual apps."
3. "Not everything moves. Design for permanent hybrid."
4. "Quick wins first. Prove the pattern. Then tackle critical."
5. "Oracle: BYOL on EC2 short-term, Aurora PostgreSQL long-term (60% cost reduction)."
