# Question: "How do you establish and enforce architecture standards at scale?"

**Also answers:**
- "How do you handle governance across multiple teams?"
- "How do you ensure compliance without being a bottleneck?"
- "How do you scale yourself as a Principal Architect?"
- "Tell me about your approach to platform standards"

---

## QUICK RECAP (Glance Before Interview)

```
├── Principle: make the right thing easy, wrong thing hard
├── Layer 1 (Preventive): SCPs, Terraform modules, account vending baseline
├── Layer 2 (Detective): Config rules, Security Hub, auto-remediation
├── Layer 3 (Advisory): TAD review, Well-Architected quarterly
├── Example: all 3 layers working together for one team
├── Result: 300 accounts governed, PCI passed, zero incidents, self-service
└── Key: "90% automated. My time goes to the 10% needing judgment."
```

---

## 5-MINUTE ANSWER

> "I approach governance at scale with a simple principle: make the right thing easy and the wrong thing hard. Let me walk you through how I implemented this across 300 accounts with multiple programme teams.
>
> **The problem I was solving:** you can't personally review every resource created across 300 accounts. You can't attend every team's deployment. If governance depends on me being in the room, it doesn't scale. So I needed a system that enforces standards without me being the bottleneck.
>
> **I built it in three layers. Let me give you concrete examples of each.**
>
> **Layer 1: things teams physically CANNOT do wrong.** SCPs at the organisation level. Example: a developer tries to create a public S3 bucket - denied. They don't get an error to investigate later - it simply doesn't work. They try to launch an EC2 instance without encryption - denied. They try to create resources in a non-approved region - denied. These are non-negotiable. Even an account admin cannot override an SCP. That's the hardest guardrail.
>
> Next level down: Terraform modules. When a team needs infrastructure, they don't write Terraform from scratch. They call our modules. The VPC module creates subnets, attaches to TGW, enables flow logs, creates endpoints - all built in. The EKS module enforces private endpoint, encrypts secrets, enables audit logging. The team didn't ask for security - they got it because the module does it by default. If I need to add a new security control - say, I want every VPC to have a specific Config rule - I update the module once. Every team inherits it on their next apply. That's governance by code, not by document.
>
> Account vending is the same idea. New account arrives pre-hardened: CloudTrail flowing, Config enabled, GuardDuty enrolled, IAM roles deployed, network attached. A team cannot get an account WITHOUT these controls. The secure path IS the only path.
>
> **Layer 2: catching things that drift or slip through.** Preventive controls cover 80%. For the rest, I need detection. AWS Config rules running across all accounts: is anything unencrypted that shouldn't be? Any security group open to the world? Any logging disabled? If Config finds a violation, two things happen: alert to the account owner, and for critical items - automatic remediation. Security group opened to 0.0.0.0/0? Lambda triggers, reverts it, notifies the team: 'this was reverted because of policy X'.
>
> Security Hub aggregates findings across all 300 accounts into one dashboard. I look at it weekly. If I see the same finding appearing in 10 accounts, that's not 10 individual problems - that's a gap in my baseline. I fix the baseline, and the finding disappears everywhere.
>
> GuardDuty for active threats - unusual API patterns, credential misuse. CloudTrail for audit - every API call logged, searchable. VPC Flow Logs for network forensics.
>
> **Layer 3: human review for complex decisions.** Automation handles the obvious. But architectural decisions - should this workload be multi-region? Is this microservice boundary correct? Is this DR strategy sufficient? - those need human judgment. That's the Architecture Review Board. Every workload going to production submits a TAD. I review against Well-Architected pillars. Missing DR? Goes back. Missing cost estimate? Goes back. Security not addressed? Goes back. I've sent TADs back with 8 findings before approving.
>
> Quarterly, I do Well-Architected reviews on existing production workloads. This caught $168K in monthly waste once - dev environments running 24/7, over-provisioned databases, no Savings Plans. Standards aren't a one-time thing - they need continuous verification.
>
> **How it all works together - one example.** A programme team requests a new account for their payment service. Account vending creates it with full baseline - that's layer 1, preventive. They deploy using our EKS module - security baked in, layer 1. They submit a TAD for review - I approve with two findings to fix, layer 3. They deploy to production. Next day, Config detects they've manually opened a security group wider than policy allows - layer 2, detective. Auto-remediation reverts it. They get a notification explaining why. Three layers, working together, without me being in the room for any of it except the TAD review.
>
> **The result:** 300 accounts governed. PCI audit passed first time. Zero public S3 incidents since SCPs deployed. Teams self-serve in 30 minutes. And I spend my time on novel architectural decisions - not chasing compliance gaps."

---

## STRUCTURE TO REMEMBER

```
1. PRINCIPLE: "right thing easy, wrong thing hard"
2. PROBLEM: "can't be in every room, need systems"
3. LAYER 1 (Preventive): SCPs + Terraform modules + account vending baseline
   EXAMPLE: public S3 denied, modules bake in security, accounts arrive hardened
4. LAYER 2 (Detective): Config rules + Security Hub + auto-remediation
   EXAMPLE: SG opened wide → auto-reverted + notification
5. LAYER 3 (Advisory): TAD review + Well-Architected quarterly
   EXAMPLE: TAD sent back with findings, quarterly review found $168K waste
6. TIE TOGETHER: one story showing all 3 layers in action
7. RESULT: 300 accounts, PCI passed, zero incidents, self-service
```

---

## FOLLOW-UP Q&A

```
"How do you handle teams that push back on standards?"
→ "I make sure the standard has a clear WHY with data. If a team pushes back,
   I listen - sometimes they have a valid exception. I provide an exception 
   process: document why, get security sign-off, time-bound review. But 
   default is: follow the standard unless you can justify why not."

"What if a team needs something your modules don't support?"
→ "If it's a common need: I update the module (benefits everyone). If it's 
   a one-off: they can build custom but it goes through TAD review and must 
   meet the same security bar. The module isn't mandatory - the STANDARD is. 
   Module just makes meeting it easier."

"How do you measure if governance is working?"
→ "Config compliance score across accounts (target >95%). Provision time 
   (<30 min). Security findings trending down quarter over quarter. Audit 
   findings: zero critical. And: are teams self-serving or bottlenecked on me?"

"How do you keep standards current?"
→ "Quarterly review. AWS releases new features, best practices evolve. I update 
   modules, SCPs, reference architectures. Post-incident: if something fails 
   because of a standards gap, that's an input to fix. Living documents."
```
