# Question: "Tell me about architecture you designed end-to-end"

**Also answers:** "Complex project you led", "Cloud migration experience", "Greenfield AWS build", "What are you most proud of?"

## QUICK RECAP
```
├── Greenfield AWS + first critical app migration (12-month deadline)
├── 4 workstreams: infra, networking, DB, DevOps. You led all 4.
├── 3 challenges: PCI fight, RDS→EC2 pivot, cutover abort 2AM
├── Result: on time, PCI passed, 99.99% uptime, enterprise standard
└── Key: TAD, Control Tower, TGW, PCI separation, pragmatism, repeatable
```

## 3-MIN ANSWER

> "Architecture I'm most proud of - I led the full build of our AWS platform from scratch and migrated our core revenue application onto it. Greenfield to production.

> Context: leadership change, licence renewals due in 12 months - multi-million. New leadership said get to cloud. Time-bound, fail and business has no platform.

> Migration divided into multiple workstreams. I was leading four: infrastructure, networking, database, and DevOps. Single point of contact for all architectural decisions. Team of 3 engineers and a DBA. App team had their own lead - I provided platform, not code decisions. TAD was my primary deliverable.

> Three things made this complex.

> First - PCI. App team wanted co-mingled. I pushed back - audit scope expands tenfold. Took numbers to compliance architect. Kept separate. Passed PCI audit first time.

> Second - database. RDS plan failed testing (3 weeks). Pragmatic pivot: Oracle on EC2 BYOL. Same engine, zero app changes, exits data centre. Phase 2 Aurora documented.

> Third - cutover night 2AM. GoldenGate lag spiked (month-end batch backlog + DX bandwidth). Made the call: abort. Added dedicated DX. Second attempt: clean, zero data loss.

> Result: 12 months delivered. Licence avoided. Platform became enterprise standard. 99.99% uptime. Repeatable."

## 5-MIN ANSWER (adds these details)

- Discovery 2 weeks → TAD → approved by ARB + security
- Landing zone: Control Tower, Terraform, OUs by PCI, SCPs, account vending (AFT)
- Networking: TGW hub, IPAM, 4 route tables (PCI isolated), inspection VPC (N-S + E-W), DX dual + hybrid DNS
- Compute: EKS (IRSA, namespaces, quotas), Helm standards, Jenkins shared library
- Database: Oracle EC2, DataGuard standby, GoldenGate over DX, 2-week parallel validation
- Observability: CloudWatch + Dynatrace + PagerDuty, baselined BEFORE migration

## FOLLOW-UP Q&A
```
"What would you do differently?" → Test with production-volume data including batch peaks
"Timeline risk?" → Weekly RAG to Director, escalated same day when cutover failed
"Why not delay?" → Licence deadline fixed, can't extend
"PCI push-back?" → Brought data (cost comparison), not just technical opinion
"Team structure?" → 3 engineers + DBA. I designed, they implemented. Critical PRs: I reviewed.
```

## 10 CHALLENGES (pick based on what they ask)
```
1. PCI segregation fight → pushed back with data, won, audit passed
2. RDS failure → pragmatic pivot to EC2, Phase 2 documented
3. Cutover abort 2AM → DX bandwidth, batch backlog, added capacity
4. Account vending breaking others → IPAM, RAM org-wide, intake form
5. Asymmetric routing → appliance mode + route table fix
6. OOMKilled pods → Java heap/off-heap, MaxRAMPercentage=75
7. ImagePullBackOff → missing S3 endpoint, added to baseline
8. Shared library broke 40 pipelines → version tags (dev→canary→stable)
9. DX failover didn't work → BGP timer + BFD + TCP keepalive
10. Secret in build log → scrubbing + banned env dump + credential binding
```
