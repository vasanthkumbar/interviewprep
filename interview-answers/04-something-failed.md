# Question: "Tell me about a time something failed in production"

**Also answers:**
- "Tell me about a mistake you made"
- "How do you handle production incidents?"
- "Tell me about a tough decision under pressure"
- "When did a plan not work out?"

---

## QUICK RECAP (Glance Before Interview)

```
PICK ONE based on what they ask:

├── "Something failed / tough decision" → Cutover Abort (from Q1 - already covered)
├── "A mistake YOU made" → Story A: Shared Library (below)
├── "Operational incident + how you improved" → Story B: Security Group (below)
└── Don't use both in same interview. Pick one.
```

---

---

## STORY A: Shared Library Broke 40 Pipelines (Your Mistake)

**Best for:** "Tell me about a mistake you made" / "Something you'd do differently"

---

### 5-MINUTE ANSWER

> "This one's on me. I broke 40 team pipelines simultaneously with a single merge.
>
> Context: I maintain the Jenkins shared library - standardised pipeline functions that every team's Jenkinsfile calls. Build, test, scan, deploy - all defined once in the shared library. About 40 pipelines reference it from the main branch.
>
> I'd added a new security scanning stage - Trivy for container vulnerability scanning. Tested it on one pipeline, it worked. Merged to main. Within 30 minutes: every pipeline that ran after my merge failed. 40 teams couldn't deploy.
>
> **What went wrong:** two mistakes. First: the shared library was referenced as `@Library('shared-lib@main')` - meaning every pipeline pulls whatever is on main, immediately. No versioning. No staged rollout. My merge was instantly live for everyone.
>
> Second: the Trivy stage I added required a Docker socket to scan images. I tested on a specific Jenkins agent that had Docker socket mounted. But our default agents - what 90% of pipelines use - run as non-root containers without Docker socket. They don't need Docker because most pipelines deploy pre-built images, not build them. My test passed on a non-standard agent. I didn't verify on the default.
>
> **Impact:** 40 pipelines broken. Teams couldn't deploy for 25 minutes. During business hours.
>
> **Immediate fix:** reverted the commit on main. Pipelines recovered within 5 minutes of the revert. Total disruption: about 25 minutes.
>
> **Permanent fix - three things.** First: version tagging. Pipelines now reference a specific tag, not main. `@Library('shared-lib@v2.3')` - pinned. I promote through stages: dev tag first (my pipelines test it), canary tag (3 volunteer teams run it for a week), then stable tag (everyone inherits). No more instant blast radius.
>
> Second: I switched Trivy to use `--input` flag on saved tar images instead of Docker socket. No socket needed. Works on every agent. The feature still shipped - just implemented correctly.
>
> Third: any change to the shared library now goes through a PR with a checklist: tested on default agent? Tested on specialised agent? Breaking change? If yes to breaking: communication plan required before merge.
>
> **Post-mortem:** blameless but honest - I was the root cause. The system didn't protect against my mistake. Now it does. Versioning means one person can't break everyone. That's the point of governance - protect the platform even from the people who build it.
>
> **Lesson I shared with the team:** if your shared library is on `@main` - you're one commit away from breaking everyone. Version it. Always. Same principle as infrastructure modules - pin versions, promote through stages, never auto-deploy untested changes to everyone simultaneously."

---

### STRUCTURE TO REMEMBER

```
1. WHAT: merged Trivy stage to shared library, broke 40 pipelines
2. WHY: no versioning (@main = instant for everyone) + tested on wrong agent
3. IMPACT: 40 teams, 25 minutes, couldn't deploy
4. IMMEDIATE: revert commit (5 min recovery)
5. PERMANENT: version tags (dev→canary→stable), Trivy without socket, PR checklist
6. POST-MORTEM: my mistake, system didn't protect, now it does
7. LESSON: "version shared libraries, same as infrastructure modules"
```

---

---

## STORY B: Security Group Change Killed Production (Operational Incident)

**Best for:** "How do you handle incidents?" / "How did you improve after a failure?"

---

### 5-MINUTE ANSWER

> "Three weeks after our migration go-live. Tuesday 2PM. Monitoring fires: payments API error rate jumped from 0.1% to 15% in 3 minutes. PagerDuty alerts on-call. They escalate to me within 5 minutes - critical revenue path.
>
> **First 10 minutes - triage.** Three things I check: what changed recently, what does the error say, what's the blast radius. CloudWatch showed: all errors were 'connection refused' to the database. App can't reach the database. But RDS console showed: database healthy, CPU normal, connections normal. The database is fine - something between the app and DB is broken.
>
> Checked: any changes in the last hour? Yes. Networking engineer applied a Terraform change to the shared VPC 30 minutes prior - security group rule cleanup. That's my suspect.
>
> **Mitigation.** Two options: investigate which specific rule is the problem (unknown time), or rollback the entire Terraform change (5 minutes, known). Revenue is being lost. I chose rollback. Told the engineer: 'revert to previous state, now.' Five minutes later: errors drop to zero. Service restored. Total impact: 35 minutes.
>
> **Root cause.** The engineer was cleaning up security group rules that looked stale. Our app SG had a rule: allow port 1521 from CIDR 10.2.0.0/16. That CIDR was from a previous subnet range before we resized the VPC months ago. Engineer saw it, thought it was leftover, removed it. But our app pods were STILL on IPs within that old range. The resize added new subnets but didn't migrate existing workloads. So 'stale' rule was actually carrying live traffic.
>
> **Why it wasn't caught.** Terraform plan showed: 'remove 1 ingress rule'. Looked correct. Nobody validated whether that rule had active traffic. Plan tells you WHAT changes, not WHO uses it.
>
> **Three permanent fixes.** First - process: before removing any SG rule, check VPC Flow Logs for that CIDR+port. Active traffic in last 30 days? Cannot remove without investigation. Added to change process.
>
> Second - detective: Config rule alerts when security groups on production databases are modified. Any change notifies me and the DBA, not just the person making the change. No silent modifications to critical path networking.
>
> Third - preventive: migrated the rule from CIDR-based to security-group-reference. Instead of 'allow 1521 from 10.2.0.0/16', it's now 'allow 1521 from sg-app-pods'. Doesn't matter what IP the pods have. Rule references identity, not address. Even if subnets change again, the rule holds. Should have been this from day one.
>
> **Post-mortem:** blameless. Engineer did the right thing - cleaning up stale rules. The process failed them. We had no mechanism to validate traffic before removing rules. My governance covered deployments but didn't cover infra cleanup changes with the same rigour. Now it does: any change to production networking gets the same review bar as a code deployment.
>
> **Broader lesson:** operational changes to shared infrastructure are as risky as new deployments. We had robust CI/CD with testing and canary for app code. But an infra 'cleanup' went through with less scrutiny because it looked simple. Simple changes to shared platforms can have outsized blast radius."

---

### STRUCTURE TO REMEMBER

```
1. INCIDENT: 2PM Tuesday, error rate 15%, app can't reach DB
2. TRIAGE: what changed? SG rule removed 30 min ago
3. MITIGATE: rollback Terraform (5 min). Fix first, investigate second.
4. ROOT CAUSE: "stale" CIDR rule was carrying live traffic (old subnet still in use)
5. WHY NOT CAUGHT: TF plan shows changes, not who's using them
6. PERMANENT FIX:
   - Flow log validation before SG removal (process)
   - Config rule alerts on production SG changes (detective)
   - SG-reference instead of CIDR (preventive - future-proof)
7. POST-MORTEM: blameless, process gap, now same rigour as deployments
8. LESSON: infra cleanup = same risk as deployment. Same review bar.
```

---

---

## FOLLOW-UP Q&A (applies to both stories)

```
"How do you run post-mortems?"
→ "Blameless. Within 48 hours. Timeline, root cause (5 whys), what prevented 
   faster detection, action items with owners and deadlines. Shared across 
   engineering. No blame - system failed, not the person."

"How do you decide rollback vs investigate?"
→ "Revenue impacted? Rollback immediately. Investigate after stability. 
   Goal is restore service, not find root cause under pressure."

"How do you prevent similar issues?"
→ "Three layers: process (validate before change), detective (alert on change), 
   preventive (design so it can't break - SG reference over CIDR). 
   Same governance model as everything else."

"What did you learn personally?"
→ "Story A: version everything shared. One commit shouldn't break everyone.
   Story B: infra cleanup is as risky as deployment. Same review bar needed."
```
