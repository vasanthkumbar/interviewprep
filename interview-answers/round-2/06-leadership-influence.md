# How Do You Influence Without Authority?

## The Principle

> "I don't mandate - I demonstrate value. Find a team with a real pain point, solve it, let them showcase the result. Build self-service so adoption doesn't require my involvement. Talk business impact to executives, not technical elegance. Make the right thing the easy thing, and people choose it themselves."

---

# REAL-WORLD STORIES (Things I Actually Did)

---

## Story 1: Database Migration Tracking (Flyway)

> "The database director came to me with a problem: SQL scripts were being shared over email. No version control, no audit trail, no idea which scripts ran on which environment. Someone would ping 'can you run this ALTER TABLE on prod?' - and if the email got lost, they'd run it again. Duplicate migrations, broken schemas, production incidents.
>
> **What I did:**
> - Researched database migration tools. Found Flyway - versioned, repeatable, integrates with CI/CD, tracks what's run where in a schema history table.
> - Built a proof of concept: took one team's 50 scattered SQL scripts, organized them into Flyway versioned migrations (V1__create_users.sql, V2__add_index.sql). Plugged into their Jenkins pipeline. Deploy now auto-runs pending migrations. Rollback with undo scripts.
> - Showed the database director: 'Every migration versioned in Git. Full audit trail. Automated. No more emails. No more duplicates. If it's not in the repo, it doesn't run.'
> - Onboarded 3 teams first. They loved it - no more chasing scripts, no more 'did this run on staging?' questions.
> - Those 3 teams told others. Within 6 months, all database teams adopted it. I didn't have to convince the rest - the early adopters did.
>
> **Result:** Zero lost migrations. Full Git history. Database deployments became part of CI/CD. The director stopped getting midnight calls about broken schemas.
>
> **Principle:** Found their pain (lost scripts, broken process). Researched a solution. Proved it with 3 teams. They evangelized to the rest."

---

## Story 2: Infrastructure Visibility for Everyone (AI-Powered)

> "Management had zero visibility into infrastructure issues. Completely dependent on platform engineers. An alert fires, manager asks 'what's happening?' - engineer spends 30 minutes gathering context, explaining in non-technical terms, then fixing. Two problems: engineers interrupted during troubleshooting, and management waiting blind.
>
> **What I did:**
> - Built an AI-powered infrastructure assistant using Kiro CLI with MCP connections to our AWS accounts, CloudWatch, and monitoring tools.
> - Anyone - manager, dev, on-call engineer - could ask in natural language: 'Why is payments-service slow right now?' 'What changed in the last hour in prod?' 'Show me the health of EKS cluster.'
> - The tool queries CloudWatch metrics, pulls recent deployments, checks pod status, correlates events - returns a clear summary. No AWS console access needed. No tribal knowledge required.
> - Rolled out to my team first. Proved it reduced context-gathering from 30 minutes to 2 minutes.
> - Then rolled to other platform teams. Managers started self-serving.
>
> **Result:** Engineers freed from 'status update' interruptions during incidents. Management got real-time visibility. MTTR reduced because engineers focused on fixing, not explaining. Cross-team adoption happened because teams saw us resolving issues faster.
>
> **Principle:** Identified the real problem (information bottleneck). Built a tool that removed it. Demonstrated speed improvement. Other teams adopted because they saw results."

---

## Story 3: Replacing Exadata with MonetDB (Cost Optimization)

> "We had large Oracle Exadata machines running analytical workloads. Exadata is designed for massive OLTP + analytics combined - enterprise-grade, incredibly expensive. But our use case was simple: columnar analytical queries on historical data. Using a cannon to shoot mosquitoes.
>
> **What I did:**
> - Knew Exadata well - understood what it was good at and what was overkill for our workload.
> - A colleague was doing a PoC with MonetDB - a columnar database from the Netherlands, open-source, designed specifically for analytical queries.
> - Worked with him: took two of our heaviest analytical use cases. Loaded same dataset into MonetDB. Ran same queries.
> - Results: MonetDB matched or exceeded Exadata performance on our workload. Columnar storage meant aggregation queries ran faster (reads only needed columns).
> - Presented to management: 'Same performance. Open-source (no Oracle licensing). Runs on standard hardware. Here's the cost comparison.'
> - Migrated analytical workloads off Exadata. Kept Exadata only for genuine OLTP that needed it.
>
> **Result:** Significant cost savings (Oracle licensing + hardware vs open-source on commodity). Performance maintained or improved.
>
> **Principle:** Knew existing system deeply enough to know it was overkill. Didn't just complain - found alternative, proved with real data, presented business impact. PoC with real use cases = undeniable evidence."

---

## Story 4: Ninja Team + Cross-Training (P1 Reduction)

> "Frequent P1 incidents. Each team only knew their own service. Cross-service issues meant finger-pointing and hours of root-cause hunting across boundaries.
>
> **What I did:**
> - Pitched 'Ninja Team' - top engineers from every team, rotating into dedicated incident response. Full-stack knowledge, authority to investigate anywhere.
> - Management denied: 'Can't pull seniors from delivery. Feature deadlines.'
> - Came back with data: 'Last quarter: 12 P1 incidents. Average MTTR 4 hours. Total burn: 200+ engineer-hours. 3 sprints lost to firefighting. One engineer per team for 2 days/month costs 10 engineer-days. We're losing 50+ to incidents. The math is clear.'
> - Also: 'Google SRE model, Netflix - proven pattern. Let me pilot one quarter.'
> - Management approved pilot. Formed ninja team: one senior from each domain.
> - Additionally started cross-team training sessions: each team teaches others how their service works.
>
> **Result:** P1 reduced 90% within two quarters. MTTR: 4 hours → 30 minutes. Ninja team became permanent. Training sessions became monthly standard.
>
> **Principle:** Management saw cost (pulled engineers). I showed the bigger cost (lost hours to incidents). Data convinced, not opinion. Pilot de-risked it."

---

## Story 5: Taming Cloud Waste at Scale (Cost Visibility Framework)

> "When I started pulling reports from our accounts, what I saw was a graveyard of forgotten resources. Hundreds of EC2 and RDS with no Savings Plans - paying full on-demand for workloads running 24/7 for years. EBS volumes detached, costing money for nothing. AMIs piling up - 3 years old, nobody deleting. FSx file systems from old PoCs. ALBs with zero targets. Non-prod databases multiplied: dev, stage, QA, UAT, perf, demo - 6 instances per team, most idle 16 hours a day. Nobody had visibility. Teams didn't know what they owned.
>
> **What I did:**
> - Built a reusable cost visibility framework - not a one-time cleanup, a permanent operating model.
> - Tagging enforcement: SCP denying resource creation without team, environment, project, expiry tags. No tag = can't create.
> - Discovery dashboards: automated inventory across all accounts - unattached EBS, old AMIs, idle ALBs, zero-connection FSx, non-prod DBs running 24/7.
> - Automated cleanup: Lambda weekly - flags orphans → Slack to team → auto-delete after 30 days if unclaimed. AMIs with no launches in 90 days → deregister.
> - Non-prod DB consolidation: moved from 6 RDS instances per team to Aurora Serverless v2 (scales to near-zero), auto-stop outside hours.
> - Savings Plans: analyzed 90-day usage, purchased 1-year Compute SP for steady-state baseline.
> - Management dashboard: total waste, waste by team, SP coverage %, month-over-month trend, top 5 actions ranked by $ impact.
> - Monthly cost review with team leads: show their dashboard, one-click cleanup, celebrate improvements.
>
> **Result:** $300K+ annual savings. 400+ orphaned resources cleaned. Non-prod DB cost reduced 60%. Savings Plan coverage: 0% → 75%. Framework runs forever - catches new waste automatically.
>
> **Principle:** Problem wasn't wastefulness - it was invisibility. No visibility = no action. Built permanent eyes on cost. Dashboards, automation, recurring reviews. The system catches waste continuously."

---

## Story 6: COVID Cost-Saving Campaign (Customer-First During Crisis)

> "During COVID, everything froze. No new projects coming in. Teams were underutilized. Budgets slashed everywhere. Most people waited for things to pick up. I saw an opportunity to deliver value when customers needed it most.
>
> **The situation:**
> - Customers under immense pressure to cut costs. CFOs demanding immediate savings.
> - Our teams had capacity but no new project work.
> - Customers paying for infrastructure they weren't fully using - offices closed, traffic changed, services idle.
>
> **What I did:**
> - Started a cost optimization campaign. Knocked on each customer's door with a simple pitch: 'Let me look at your AWS spend. No project needed. No budget approval. I'll find savings and implement them.'
> - Built a repeatable framework:
>   - Week 1: Pull Cost Explorer data, identify top waste (idle resources, oversized, no commitments, unattached storage, non-prod 24/7)
>   - Week 2: Present findings with specific $ savings per action. Prioritized by effort vs impact.
>   - Week 3-4: Implement - right-size, schedule shutdowns, Savings Plans, clean orphans, consolidate non-prod
>   - Handover: dashboard showing before/after, ongoing monitoring
> - First customer: found $40K/month waste in 2 weeks. Thrilled.
> - Echoed the framework across my whole team: 'Here's the playbook. Each of you take 2 customers. Use this template.'
> - Team multiplied: 8 engineers × 2-3 customers each, running simultaneously.
> - Shared results with leadership weekly: cumulative savings ticker, customer testimonials, team utilization.
>
> **Result:** Hundreds of thousands in savings across multiple customers. Team fully utilized during COVID (no bench, no layoff risk, high morale). Customers remembered who helped during crisis - when budgets recovered, we were first call for new work. Framework became permanent: every engagement now starts with a cost review.
>
> **Principle:** When there's no work coming to you, CREATE value. Cost optimization was exactly what customers needed during crisis. Built the framework, trained the team, multiplied impact. Turned idle capacity into customer loyalty."

---

# ADDITIONAL STORIES (Scenarios I Can Speak To)

---

## Story 6: Getting 50 Teams to Adopt EKS Platform (Golden Path)

> "Built a new container platform on EKS. 50 teams happily deploying on EC2 with their own scripts. Nobody asked for EKS. Nobody wanted to migrate.
>
> **What I did:**
> - Didn't mandate. Found ONE team with painful deployments (30-min deploys, frequent rollback failures).
> - Migrated their service. Deploy time: 30 min → 3 min. Zero-downtime rollbacks.
> - Their team lead presented at engineering all-hands. Not me - them.
> - Three teams asked to be next. Then ten. Snowball.
> - Built self-service: Terraform module + Helm chart + docs. Onboard in a day without me.
>
> **Result:** Organic adoption across the org. Self-service onboarding.
>
> **Principle:** Don't mandate. Demonstrate value. Let early adopters advocate. Make the right thing the easy thing."

---

## Story 7: Convincing a Senior Engineer to Change Approach

> "A senior principal was designing a new service with shared database pattern - 4 microservices reading/writing same tables. Data coupling, schema nightmares ahead.
>
> **What I did:**
> - Didn't say 'you're wrong.' Didn't escalate.
> - Asked questions: 'What happens when service A needs a schema change? How do you deploy independently? What's the blast radius of a bad migration?'
> - Drew both architectures. Showed: shared DB means one bad migration takes down all 4 services. With APIs: one fails, others continue.
> - Offered: 'Let me help design the API contracts. Takes a day. Saves months.'
> - They said: 'Hadn't thought about migration coupling. Let's do APIs.'
>
> **Result:** Clean service boundaries. Independent deployments. No cascading failures.
>
> **Principle:** Ask questions that make them see the problem. Don't tell people wrong - help them discover it. Offer to solve WITH them. Ego intact."

---

## Story 8: Getting VP Buy-In for Observability Investment

> "Needed $200K for centralized observability. VP: 'We already have CloudWatch. Why spend more?'
>
> **What I did:**
> - Didn't talk tech. Pulled data: last quarter's P1 incidents. MTTR 4 hours. 3 of 5 incidents took 2+ hours just to FIND which service was failing.
> - Translated: '4 hours × 5 incidents × $50K revenue/hour = $1M lost per quarter. This investment reduces MTTR to 30 minutes. Payback in one incident.'
> - One-page comparison: current (siloed, slow) vs proposed (correlated, fast). Cost vs save.
> - VP approved same meeting.
>
> **Result:** Full observability platform deployed. MTTR dropped as projected.
>
> **Principle:** Executives care about revenue, risk, cost. Not technical elegance. Show the math. One page, not a deck."

---

## Story 9: Handling Resistance to Security Standards (Egress Firewall)

> "Implemented policy: all traffic through centralized egress firewall. Dev teams pushed back: 'Adds latency. Slows deployments. Don't need this.'
>
> **What I did:**
> - Didn't hide behind 'compliance requires it.'
> - Acknowledged: 'You're right, 2ms added. Let me show what it prevents.'
> - Showed: real incident from another company. Compromised pod called C&C, exfiltrated data. Without filtering: nothing stopped it.
> - Compromised: latency-critical services get documented exception with compensating controls.
> - Made it easy: teams submit PR with domain needed. Approved in hours.
>
> **Result:** Full adoption. Zero friction complaints after the process was streamlined.
>
> **Principle:** Acknowledge the cost. Show the risk. Offer exceptions with controls. Remove friction from compliance."

---

## Story 10: Cross-Team Standard Without a Mandate (API Gateway)

> "Three teams building similar API gateways independently. Different auth, different rate limiting. Reinventing the wheel. Impossible to reason about security across the org.
>
> **What I did:**
> - Invited all three tech leads. Asked: 'What problems are you each solving? What's painful?'
> - Common ground: all struggling with auth token validation and rate limiting.
> - Proposed: 'One shared gateway. You stop maintaining yours. I maintain it. Auth, rate limiting, observability for free.'
> - Built it WITH their input (they chose the tech).
> - All three migrated in a month. Fourth team adopted without asking.
>
> **Result:** Single governed gateway. Consistent security. Teams freed from ops burden.
>
> **Principle:** Find shared pain. Include them in design. Maintain it as platform (remove their ops burden). Adoption follows."

---

## The Pattern Across All Stories

```
FORMULA:
1. Find the REAL pain (not assumed - actual, measurable)
2. Research/build the solution (don't just identify problems - solve them)
3. Prove with data/PoC (not opinion - evidence)
4. Start small (3 teams, one pilot, one PoC)
5. Let results speak (early adopters, before-after metrics)
6. Frame for audience (engineers: tech value. Management: cost/risk)
7. Make it self-service (adoption without your involvement)

HOW I SAY IT:
├── To engineers: "Here's a better way. Let me show you."
├── To tech leads: "What if we solved this together? You stop maintaining, I maintain."
├── To VPs: "Here's the cost of inaction. Here's the ROI. One quarter pilot."
└── To resisters: "I hear you. Here's the trade-off. Here's the exception path."
```

---

## One-Liner Summary

> "I influence by demonstrating value, not mandating. Find shared pain, prove the solution with real data, start with early adopters, make adoption self-service. For executives: translate to business impact. For engineers: remove their toil. For resisters: acknowledge cost, show risk, offer exceptions. People adopt what makes their life easier."
