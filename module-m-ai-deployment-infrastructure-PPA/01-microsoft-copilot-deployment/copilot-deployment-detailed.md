# Microsoft Copilot Deployment - Full Enterprise Guide

---

## What It Is

```
Microsoft Copilot = AI assistant embedded INTO Microsoft 365 apps.
├── Word: "summarize this document", "write a proposal based on..."
├── Excel: "analyze this data", "create a formula for..."
├── PowerPoint: "create a presentation from this doc"
├── Outlook: "summarize this email thread", "draft a reply"
├── Teams: "summarize this meeting", "list action items"
├── GitHub Copilot: code completion in IDE (separate product)
└── All powered by: GPT-4 via Azure OpenAI (Microsoft's Bedrock equivalent)
```

---

## What Infrastructure Does It Need?

```
IT'S NOT LIKE BEDROCK (you don't build anything).
It's a PRODUCT you ENABLE. Microsoft hosts everything.

PREREQUISITES:
├── Microsoft 365 E3 or E5 licenses (already have)
├── Copilot add-on license ($30/user/month)
├── Entra ID (Azure AD) - for identity (already have)
├── Data in Microsoft ecosystem:
│   ├── SharePoint (documents)
│   ├── OneDrive (personal files)
│   ├── Exchange (email)
│   ├── Teams (chats, meetings)
│   └── Copilot searches ALL of these
└── Internet connectivity (Copilot runs in Microsoft cloud)

YOU DON'T BUILD:
├── No VPC needed
├── No Lambda needed
├── No API Gateway needed
├── No vector database needed
└── Microsoft handles EVERYTHING (that's why $30/user/month)
```

---

## How You Deploy It (The Process)

```
STEP 1: LICENSING
├── Procurement buys Copilot licenses ($30/user/month)
├── Assign to users via Microsoft 365 admin center
└── Or: assign to AD groups (all managers get it automatically)

STEP 2: DATA READINESS (THE HARD PART)
├── Copilot searches EVERYTHING the user has access to in M365
├── Problem: SharePoint permissions are often a MESS
│   ├── Old files shared with "everyone" by mistake
│   ├── Sensitive docs in wrong SharePoint site
│   ├── People left company but still have shared files
│   └── If user can access it → Copilot can find it and surface it
├── BEFORE enabling: AUDIT SHAREPOINT PERMISSIONS
│   ├── Review: who has access to what?
│   ├── Fix: overshared sites, orphaned permissions
│   ├── Sensitivity labels: mark confidential docs
│   └── This takes WEEKS (biggest blocker)

STEP 3: SECURITY & GOVERNANCE
├── Sensitivity labels (Microsoft Purview)
├── Data Loss Prevention (DLP) policies
├── Retention policies for Copilot conversations
└── Audit logs (Purview compliance portal)

STEP 4: PILOT (50-100 users, 4-6 weeks)
STEP 5: ROLLOUT (team-by-team, 2-3 months)
```

---

## SharePoint Permission Audit - Who Does What

```
NOT ONE TEAM. Joint effort:

├── IT / M365 Admin Team: runs tools, generates reports
├── Data Owners (each team/dept): review THEIR content permissions
├── Security / Compliance Team: defines policies, validates
├── You (Platform Architect): designs process, picks tools, coordinates
└── Project Manager: tracks who reviewed what

In practice:
├── IT runs scan → generates report
├── Report sent to team leads: "here's what your team shares, review"
├── Team leads confirm or revoke permissions
├── Security spot-checks
└── Takes 4-8 weeks across large org
```

---

## Tools Used for Permission Audit

```
MICROSOFT NATIVE (included in M365 E5 / Purview):

├── SharePoint Admin Center:
│   ├── Site-level sharing reports
│   ├── "Anyone" links report (externally shared)
│   ├── Oversharing report (built-in)
│   └── Site permissions export
│
├── Microsoft Purview:
│   ├── Data Access Governance (DAG):
│   │   ├── Shows overshared sites
│   │   ├── Sites shared with "Everyone except external"
│   │   ├── Sensitivity label coverage report
│   │   └── Risk scoring per site
│   ├── Content Explorer: what sensitive data exists where
│   ├── Activity Explorer: who accessed what recently
│   └── Auto-labeling: scan content, apply sensitivity labels
│
├── Copilot Readiness Report (built-in):
│   ├── Specifically for pre-Copilot audit
│   ├── Shows overshared content Copilot would surface
│   ├── Risk score per site
│   └── Available in SharePoint Admin Center
│
├── Entra ID Access Reviews:
│   ├── Automated "do you still need access?" prompts
│   ├── Owners review quarterly
│   └── Auto-revoke if no response in 14 days

THIRD-PARTY (if you need more):
├── AvePoint: permission reporting, auto-remediation
├── ShareGate: migration + permission audits
├── Varonis: data security, anomaly detection
└── Netwrix: audit trail, compliance

SCRIPTING (custom reports):
├── PowerShell + PnP module:
│   ├── Get-PnPSiteCollectionAdmin
│   ├── Get-PnPGroup | Get-PnPGroupMembers
│   ├── Get-PnPSharingLinks (find "anyone" links)
│   └── Export to CSV for team leads
└── Microsoft Graph API: programmatic access
```

---

## The Permission Audit Process (Step by Step)

```
WEEK 1: DISCOVERY
├── Run SharePoint Admin oversharing report
├── Run Copilot Readiness report
├── Export: all sites, all sharing links, all "Everyone" permissions
├── Identify top 20 high-risk sites
├── Create JIRA epic: "SharePoint Permission Remediation"
│   ├── 20 sub-tasks (one per high-risk site)
│   ├── Assigned to data owners
│   └── Due: 3 weeks
└── Present to Director: "Here's what we found. Here's the risk."

SAMPLE FINDING:
├── "Architecture Decisions" site:
│   ├── Contains: network diagrams, IAM designs, DR plans
│   ├── Shared with: "Everyone except external" (15,000 users)
│   ├── Should be: platform team only (50 people)
│   ├── Risk: any employee asks Copilot "show network architecture"
│   └── Fix: restrict to AD group "platform-engineering"

WEEK 2-3: REMEDIATION
├── Daily standup with M365 admin (15 min)
├── Chase data owners who haven't responded
├── Escalate blockers to Director
├── Update JIRA tasks
└── Security spot-checks random sites

WEEK 4: VALIDATION
├── Re-run report: how many "Everyone" shares remain?
├── Before: 47 sites overshared
├── After: 3 remaining (justified - company announcements)
├── Security sign-off: "approved to proceed"
└── Documented in TAD appendix
```

---

## Governance Framework (What You Defined)

```
SENSITIVITY LABELING TAXONOMY:

| Label               | Applies to                    | AI behaviour              |
|---------------------|-------------------------------|---------------------------|
| Public              | External marketing, blog      | AI surfaces to anyone     |
| Internal            | General company docs          | AI surfaces to employees  |
| Confidential        | Team-specific, architecture   | AI surfaces to team only  |
| Highly Confidential | HR, Finance, PCI, credentials | AI blocked from surfacing |

HOW DEFINED:
├── Workshop with Security lead + DPO + Legal (2 hours)
├── Mapped to existing data classification policy
├── Added AI-specific rules
├── Documented in governance wiki
└── Approved by CISO

---

ACCESS REVIEW PROCESS:
├── Frequency: quarterly for Confidential+, annual for Internal
├── Method: Entra ID Access Reviews (automated)
│   ├── Email to data owner: "45 people have access. Still needed?"
│   ├── Owner: Approve / Deny per user
│   ├── No response 14 days → auto-revoke
│   └── Full audit trail
├── Scope: all SharePoint sites with Confidential+ label
└── Reported: monthly compliance dashboard

---

DLP POLICIES:

Rule 1: Credit card pattern in document
├── Action: block external sharing, alert security
Rule 2: "salary" + "band" keywords in HR sites
├── Action: restrict to HR group, block Copilot surfacing
Rule 3: AWS access keys (AKIA pattern) in any document
├── Action: alert security immediately, quarantine
Rule 4: Source code files shared externally
├── Action: block, notify owner
```

---

## Rollout Gating Criteria (What You Enforced)

```
BEFORE ANY TEAM GETS COPILOT/KIRO:

GATE 1: Permission audit complete
├── Verified: M365 admin re-runs report, zero "Everyone" shares
├── Sign-off: data owner confirms
└── Evidence: JIRA task Done

GATE 2: Sensitivity labels applied (>80% coverage)
├── Verified: Purview report
├── Auto-labeling running for remainder
└── Evidence: Purview dashboard screenshot

GATE 3: Users completed mandatory training (15-min module)
├── Verified: LMS completion list
└── Covers: don't paste secrets, verify outputs, you're responsible

GATE 4: Team lead accepts responsibility
├── Verified: signed email/form
└── "I understand AI access. I'm the escalation point."

ALL FOUR MET → team enabled. Missing any → wait.
```

---

## Your Role as Platform Architect

```
YOU DON'T:
├── Manually review SharePoint permissions (data owners)
├── Buy licenses (procurement)
├── Configure labels in Purview UI (M365 admin team)
├── Train end users on Copilot (L&D/training)
└── Click through SharePoint admin (IT ops)

YOU DO:
├── DESIGN the overall approach
├── DECIDE tools/frameworks
├── DEFINE security posture (policies, labels, DLP)
├── ARCHITECT integration (how Copilot fits existing infra)
├── PRESENT to leadership (risk, cost, timeline)
├── COORDINATE across teams (IT, Security, Data Owners, Legal)
├── SET STANDARDS that M365 admin implements
├── DEFINE gating criteria
└── WRITE the TAD

HIERARCHY:
├── Director: owns budget, approves recommendation
├── YOU: designs approach, coordinates, presents technical recommendation
├── M365 Admin: implements your decisions in tooling
├── Security Team: reviews your framework, approves
└── Data Owners: review their content, remediate permissions
```

---

## Integration Architecture (What You Designed)

```
┌─────────────────────────────────────────────────────┐
│ IDENTITY LAYER                                       │
│ Entra ID → SSO → all tools (Copilot, Kiro, AWS)    │
└──────────────────────┬──────────────────────────────┘
                       │
        ┌──────────────┼──────────────────┐
        v              v                  v
┌──────────────┐ ┌──────────────┐ ┌──────────────────┐
│ M365 Copilot │ │ Kiro (AWS)   │ │ Bedrock KB Bot   │
│ SharePoint   │ │ PrivateLink  │ │ PrivateLink      │
│ Purview DLP  │ │ Pre-prompt   │ │ Bedrock          │
│ Sensitivity  │ │ scanner      │ │ Guardrails       │
│ labels       │ │ Rate limits  │ │ IAM              │
└──────────────┘ └──────────────┘ └──────────────────┘
        │              │                  │
        v              v                  v
┌─────────────────────────────────────────────────────┐
│ OBSERVABILITY                                        │
│ Copilot: Purview audit | Kiro/Bedrock: CloudTrail   │
│ All → SIEM (Splunk/Sentinel) for correlation        │
└─────────────────────────────────────────────────────┘
```

---

## Why You Opted Out of Copilot

```
DECISION RATIONALE:
1. COST: $1.8M/year vs <$50K (Kiro + Bedrock)
2. DATA RESIDENCY: traffic through Microsoft vs stays in our AWS
3. CLOUD STRATEGY: AWS-primary, don't add Microsoft dependency
4. CUSTOMIZATION: can't enforce our specific guardrails
5. LOCK-IN: GPT-4 only vs multi-model (Bedrock)
6. CONTROL: can't audit prompts, can't set per-team limits

WHAT WE CHOSE:
├── Kiro: developer coding assistance
├── Bedrock: custom AI tools (Confluence bot, future agents)
├── Copilot: deferred, re-evaluate in 6 months for business users
└── Saved: $1.8M/year
```

---

## Why You Still Need To KNOW Copilot

```
├── Team may deploy it for non-engineering users later
├── Shows multi-cloud awareness (not just AWS)
├── You evaluated it (shows decision-making capability)
├── Principal Architect = knows all options, picks the right one
└── If asked "how would you deploy Copilot?":

"Enable licensing, audit SharePoint permissions first (biggest risk),
apply sensitivity labels, set DLP policies, pilot with 100 users,
gate on permission remediation, then phased rollout. The hard part
isn't technology - it's data governance. Years of overshared content
suddenly becomes discoverable through AI."
```

---

## Real Issues Companies Face

```
1. PERMISSIONS MESS:
   Copilot showed HR salary data via overshared SharePoint.
   FIX: audit permissions BEFORE enabling. 80% of the work.

2. COST JUSTIFICATION:
   $30/user. CFO: "prove it's worth it."
   FIX: pilot with metrics (time saved, adoption, surveys)

3. DATA QUALITY:
   Copilot summarized meeting but transcript was wrong (bad audio).
   FIX: training - "AI assists, you verify. You're responsible."

4. OVER-SHARING:
   Copilot references docs from OTHER teams user technically has access to.
   FIX: tighten permissions, sensitivity labels
```

---

## Interview Narrative

> "I led the end-to-end AI tooling strategy. Started with technical evaluation - built POCs on Bedrock, tested Kiro, assessed Copilot requirements. Found 47 SharePoint sites overshared with 'Everyone' - enabling Copilot without fixing that would be a data exposure risk.
>
> Designed the governance framework: four-level sensitivity labeling, quarterly access reviews via Entra ID, DLP policies for PCI/PII, and gating criteria every team must pass. Coordinated Security, M365 admin, Legal, and 20 data owners to remediate permissions over 6 weeks.
>
> Presented full architecture to Director and VP: identity layer, network paths, observability, cost model, how Copilot/Kiro/Bedrock fit together. Recommendation accepted: Kiro for developers, Bedrock for custom tools, Copilot deferred. Saved $1.8M/year while delivering same productivity through Kiro."

---

## Defensive Q&A

```
Q: "How do you deploy Copilot?"
A: "Enable licensing, audit SharePoint permissions (biggest risk), apply
    sensitivity labels, DLP policies, pilot 100 users, then phased rollout.
    Hard part: data governance, not technology."

Q: "Why not Copilot?"
A: "$1.8M/year, data residency concerns, we're AWS-primary, limited
    customization. Kiro + Bedrock: same outcome, fraction of cost, full control."

Q: "What if leadership insists on Copilot later?"
A: "I've designed the prerequisites already. Permission audit framework exists.
    If business users need it (non-engineering), we can enable safely because
    the governance is already in place. It's a 6-week execution, not starting
    from scratch."

Q: "How long does the SharePoint audit take?"
A: "6-8 weeks for a large org. Week 1: discovery (run reports). Week 2-5:
    data owners remediate. Week 6: validate and sign off. The delay isn't
    technical - it's chasing 20 data owners to review their content."

Q: "What tools did you use?"
A: "Microsoft native: Copilot Readiness Report, Purview Data Access Governance,
    Entra ID Access Reviews, auto-labeling policies. PowerShell PnP module for
    custom reports. No third-party tools needed for our scale."
```
