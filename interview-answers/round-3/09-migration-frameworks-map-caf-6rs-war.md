# 09 — Migration Frameworks: MAP, CAF, 6 Rs, Well-Architected

> How the AWS migration frameworks fit together and sequence. MAP frames the program, CAF
> checks readiness, the 6 Rs decide per-app strategy, WAR validates the workload.

---

## THE BIG PICTURE (three levels)

- **CAF** = the *foundation/readiness* framework (are you organizationally ready?)
- **MAP** = the *program* that runs the migration (the structured journey)
- **6 Rs** = the *tactics* for migrating each individual application

CAF prepares the org, MAP structures the program, the 6 Rs are applied per workload inside it.

---

## AWS CAF (Cloud Adoption Framework) — readiness

Organizational readiness across **6 perspectives** (first three non-technical, last three
technical):

| Perspective | Focus |
|---|---|
| **Business** | Outcomes, value, alignment |
| **People** | Skills, roles, training, culture |
| **Governance** | Managing/measuring investments, risk |
| **Platform** | Building the cloud environment, architecture |
| **Security** | Security and compliance |
| **Operations** | Running and operating workloads |

**How a CAF assessment runs:** triggered when leadership commits to cloud → cross-functional
workshops/interviews → score current vs target maturity per perspective → gaps → a prioritized
**roadmap** (+ sometimes a Cloud Center of Excellence). Outputs feed MAP's Assess phase.

**Is there a questionnaire?** Yes — the AWS Cloud Adoption Readiness Tool (CART) + CAF
whitepaper capabilities + partner-led Migration Readiness Assessments. Exact questions/tooling
change across versions; the stable method is current-vs-target-vs-gap across the 6 perspectives.

---

## AWS MAP (Migration Acceleration Program) — the journey

Three phases:

| Phase | What happens |
|---|---|
| **1. Assess** | Readiness, business case, TCO — *uses CAF here* |
| **2. Mobilize** | Build the foundation (landing zone), fix CAF gaps, plan each app's 6 Rs |
| **3. Migrate & Modernize** | Actually move/modernize workloads — *execute the 6 Rs* |

---

## THE 6 Rs — per-application strategy

| Strategy | Meaning | Example |
|---|---|---|
| **Rehost** | Lift and shift (as-is) | VM → EC2 unchanged |
| **Replatform** | Lift, tinker, shift (minor optimization) | DB → RDS (managed) |
| **Repurchase** | Drop and buy SaaS | Self-hosted CRM → Salesforce |
| **Refactor** | Re-architect cloud-native | Monolith → microservices/serverless |
| **Retire** | Decommission | Turn off redundant apps |
| **Retain** | Keep on-prem (for now) | Legacy app that can't move yet |

*(Sometimes "7 Rs" adds **Relocate** — e.g., moving VMware workloads wholesale.)*

---

## WELL-ARCHITECTED REVIEW (WAR) — workload quality

Assesses a **specific workload's architecture** against **6 pillars**:

Operational Excellence · Security · Reliability · Performance Efficiency · Cost Optimization ·
Sustainability

Done *during/after* a workload is designed/built, and repeated over its lifecycle.

---

## CAF vs WAR (don't conflate the two "sixes")

| | CAF | Well-Architected Review |
|---|---|---|
| Assesses | Org readiness to adopt cloud | A specific workload's architecture |
| Scope | Broad (org, strategy, people) | Narrow (one app) |
| When | Early, before/around migration | During/after a workload is built |
| Structured around | **6 Perspectives** | **6 Pillars** |
| Includes non-technical? | Yes | No — purely technical |
| Output | Readiness gaps + roadmap | Architectural risks + fixes |
| Frequency | Once per journey (revisited) | Repeated per workload |

Only **Security** appears in both — and even then CAF asks "is the org's security strategy
ready?" while WAR asks "is this workload's IAM/encryption/threat-detection sound?"

**Analogy:** CAF = are you ready to get into the restaurant business (funding, staff, licenses)?
WAR = a health/quality inspection of one specific dish/kitchen.

---

## HOW THEY SEQUENCE (the clean framing)

```
MAP mindset (frames the whole program)
│
├── ASSESS ──────▶ CAF (is the organization ready?)
│                  + 6 Rs (how does each app move?)
│
├── MOBILIZE ────▶ build the foundation / fix CAF gaps
│                  (platform gap → build the landing zone)
│
└── MIGRATE ─────▶ WAR (is the workload built well?)
                   during or after — revisited over its life
```

One-liner:
> "MAP is the program mindset. In Assess, CAF checks organizational readiness and the 6 Rs
> decide how each app moves. During or after Migrate, a Well-Architected Review validates the
> workload — and I revisit it over the workload's life."

Why "during or after" on WAR:
- **During** — review as you design/build (catch issues before go-live, cheaper to fix).
- **After** — re-review the live workload periodically (WAR is meant to be repeated).

---

## HOW THEY RELATE (the crisp summary)

- **CAF** tells you *if/where you're ready* (org readiness, 6 perspectives).
- **MAP** gives you *the structured program* (Assess → Mobilize → Migrate).
- **6 Rs** tell you *how to move each app* (per-workload strategy).
- **WAR** tells you *if the workload is built well* (6 pillars, technical quality).

CAF feeds MAP's Assess; the 6 Rs are chosen in Assess/Mobilize; WAR validates in Migrate.
**CAF = readiness, MAP = journey, 6 Rs = tactics, WAR = workload quality.**

---

## CRISP INTERVIEW LINE

> "I frame a migration with a MAP mindset — Assess, Mobilize, Migrate. In Assess I use the CAF
> to check organizational readiness across its six perspectives — business, people, governance,
> platform, security, operations — which surfaces gaps early, and I frame the app portfolio
> against the 6 Rs. In Mobilize I fix those gaps and build the landing zone. In Migrate I move
> the workloads and run a Well-Architected Review against its six pillars to validate quality —
> revisiting it over the workload's life. So CAF is organizational readiness, the 6 Rs are
> per-app strategy, MAP is the overall journey, and Well-Architected is workload quality — and I
> keep the two 'sixes' distinct: CAF perspectives are strategic, WAR pillars are technical."

---

## ONE-LINE TAKEAWAY

**CAF = readiness (6 perspectives). MAP = journey (Assess → Mobilize → Migrate). 6 Rs = per-app
strategy (Rehost/Replatform/Repurchase/Refactor/Retire/Retain). WAR = workload quality (6
pillars). Sequence: MAP frames it; CAF + 6 Rs in Assess; landing zone in Mobilize; WAR during/
after Migrate. Don't conflate CAF's 6 perspectives (strategic) with WAR's 6 pillars (technical).**
