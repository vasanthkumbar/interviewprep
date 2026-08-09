# Question: "Tell me about a piece of architecture you designed end-to-end"

**Also answers:**
- "Walk me through a complex project you led"
- "Tell me about your cloud migration experience"
- "How do you approach a greenfield AWS build?"
- "What architecture are you most proud of?"

---

## QUICK RECAP (Glance Before Interview)

```
├── Greenfield AWS + first critical app migration (12-month deadline)
├── 4 workstreams: infra, networking, DB, DevOps. You led all 4.
├── 3 challenges: PCI fight, RDS→EC2 pivot, cutover abort 2AM
├── Result: on time, PCI passed, 99.99% uptime, enterprise standard
└── Key words: TAD, Control Tower, TGW, PCI separation, pragmatism, repeatable
```

---

## 3-MINUTE ANSWER

> "The architecture I'm most proud of - I led the full build of our AWS platform from scratch and migrated our core revenue application onto it. Greenfield to production.
>
> Context: leadership change, licence renewals due in 12 months - multi-million. New leadership said get to cloud. Time-bound, fail and business has no platform.
>
> The migration was divided into multiple workstreams. I was leading four: infrastructure, networking, database, and DevOps. I was the single point of contact for all architectural decisions. Team of 3 engineers and a DBA. App team had their own lead - I provided the platform, didn't own their code decisions. The TAD was my primary deliverable.
>
> Three things made this complex.
>
> **First** - PCI. App team wanted co-mingled. I pushed back - audit scope expands tenfold, compliance cost doubles. Took the numbers to our compliance architect. Kept them separate. Passed PCI audit first time.
>
> **Second** - database. RDS plan failed testing (3 weeks). Pragmatic pivot: Oracle on EC2 BYOL. Same engine, zero app changes, still exits the data centre. Phase 2 to Aurora documented.
>
> **Third** - cutover night 2AM. GoldenGate lag spiked (month-end batch backlog + DX bandwidth). Made the call: abort. Added dedicated DX. Second attempt: clean, zero data loss.
>
> Result: 12 months delivered. Licence renewal avoided. Platform became the enterprise standard. 99.99% uptime. Repeatable - next team doesn't start from zero."

---

## 5-MINUTE ANSWER (Adds These Details)

| Layer | What You Designed |
|-------|-------------------|
| Discovery | 2 weeks → dependency map → TAD → approved by ARB + security |
| Landing Zone | Control Tower, Terraform, OUs by PCI, SCPs, account vending (AFT) |
| Networking | TGW hub, IPAM, 4 route tables (PCI isolated), inspection VPC (N-S + E-W), DX dual + hybrid DNS |
| Compute | EKS (IRSA, namespaces, quotas), Helm standards, Jenkins shared library |
| Database | Oracle EC2, DataGuard standby, GoldenGate over DX, 2-week parallel validation |
| Observability | CloudWatch + Dynatrace + PagerDuty, baselined BEFORE migration |

---

## FOLLOW-UP Q&A

| Question | Your Answer |
|----------|-------------|
| "What would you do differently?" | Test with production-volume data including batch peaks. Monitor trail queue depth, not just time lag. |
| "How did you manage timeline risk?" | Weekly RAG to Director. Escalated same day when cutover failed. No surprises. |
| "Why not just delay the migration?" | Licence deadline fixed - 12 months. Can't extend. Business has no platform if we miss it. |
| "How did you handle the PCI push-back?" | Brought data (cost comparison over 3 years), not just technical opinion. Compliance architect backed me. |
| "Tell me about your team structure." | 3 engineers + DBA. I designed, they implemented. Critical PRs (OUs, SCPs, TGW): I reviewed myself. |
| "Why Oracle EC2 instead of RDS?" | 3 issues: PL/SQL edge cases, performance regression, hard-coded TNS deps. All 3 + deadline = too risky. EC2 = safe path. |

---

## 10 CHALLENGES (Pick Based on What They Ask)

| # | Challenge | One-Line Summary |
|---|-----------|-----------------|
| 1 | PCI segregation fight | Pushed back with compliance cost data, won, audit passed first time |
| 2 | RDS testing failure | Pragmatic pivot to Oracle EC2 BYOL, Phase 2 Aurora documented |
| 3 | Cutover abort at 2AM | DX bandwidth + batch backlog, added capacity, second attempt clean |
| 4 | Account vending breaking other teams | IPAM, org-wide RAM share, intake form for SSO |
| 5 | Asymmetric routing after inspection | Enabled TGW appliance mode + fixed route tables |
| 6 | OOMKilled pods under load | Java off-heap problem, MaxRAMPercentage=75, platform standard |
| 7 | ImagePullBackOff in private subnets | Missing S3 gateway endpoint, added to VPC baseline |
| 8 | Shared library broke 40 pipelines | Version tags: dev→canary→stable rollout |
| 9 | DX failover didn't actually work | BGP timer 180→30s, enabled BFD, TCP keepalive 60s |
| 10 | Secret leaked in Jenkins build log | Log scrubbing, banned env dump, credential binding only |

---

## WHICH CHALLENGE FOR WHICH QUESTION

```
"Tell me about a challenge"         → #3 (cutover abort) or #2 (RDS failure)
"Tell me about a technical issue"   → #5 (asymmetric routing) or #6 (OOMKill)
"Tell me about a conflict"          → #1 (PCI segregation push-back)
"Something that failed"             → #8 (shared library broke pipelines)
"How do you handle pressure"        → #3 (2AM abort decision)
"Security-related challenge"        → #10 (secret in build log)
"Lessons learned"                   → #9 (DX failover) or #7 (VPC endpoints)
"Scaling/platform challenge"        → #4 (account vending for other teams)
```
