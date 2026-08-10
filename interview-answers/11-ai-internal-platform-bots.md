# Question: "What else are you building with AI? / What's on your roadmap?"

**Also answers:**
- "How do you see AI being used beyond coding assistance?"
- "Give me an example of platform thinking"
- "How do you reduce toil in the organisation?"
- "What's your vision for the AI platform?"

---

## QUICK RECAP

```
├── Vision: automate repetitive knowledge tasks (search, boilerplate, repeated Qs)
├── Bot 1: Confluence search (LIVE - 200 users, $370/month)
├── Bot 2: Onboarding assistant (BUILDING - new joiner questions)
├── Bot 3: Document templates (BUILDING - TAD/runbook scaffolding)
├── Bot 4: Training assistant (PLANNED - curated learning paths)
├── Platform: same Bedrock, KB per domain, guardrails, SSO, PrivateLink
└── Principle: "not building bots - building a platform FOR bots"
```

---

## 3-MINUTE ANSWER

> "The Confluence bot was my first AI tool on Bedrock. But I'm building it into a broader internal AI platform.
>
> **The vision:** every repetitive knowledge task that wastes engineering time should be automated with AI. Not replacing people - removing toil of searching, writing boilerplate, answering repeated questions.
>
> **Bot 1: Confluence knowledge search (live).** Engineers ask questions, get answers from 5000 pages in 3 seconds with citations. Serving 200 managers. $370/month.
>
> **Bot 2: New employee onboarding (building).** New joiner's first week: 'how do I get AWS access?', 'where's VPN guide?', 'who do I ask about X?' They ask 10 people or search 20 pages. Building a bot that knows all answers. Slack command: '/ask-onboard how do I get AWS access?' → instant answer with right links. Reduces onboarding from weeks to days.
>
> **Bot 3: Templated document creation (building).** Every TAD same structure. Every runbook same sections. Today: people copy old docs (inconsistent, miss sections). Bot generates scaffold: 'create TAD for service X' → full template, correct sections, prompts for what to write. Consistency without manual enforcement.
>
> **Bot 4: Training assistant (planned).** Hundreds of internal training materials nobody can find. Bot searches: 'how do I learn Terraform?' → curated path from our own materials.
>
> **The platform underneath is the same.** Bedrock, Knowledge Bases (one per domain), guardrails, PrivateLink, SSO, cost tracked per bot. Build platform ONCE. Each new bot: just a new knowledge base + prompt. Days, not months.
>
> **Principle:** I'm not building bots. I'm building a platform where any team can say 'I want an AI assistant for X' and the foundation exists. Auth, guardrails, networking, cost tracking - done. They just need data source + prompt. Hard part is done. Bots are configuration."

---

## FOLLOW-UP Q&A

```
"How do you prioritise which bot to build next?"
→ "Impact × effort. Onboarding: high impact (every new joiner), low effort 
   (docs already exist, just need KB). Document templates: high impact 
   (consistency across org), medium effort. Training: medium impact, higher 
   effort (content scattered). Onboarding first."

"How do you measure success?"
→ "Bot 1: questions answered per week, satisfaction score, time saved. 
   Bot 2: onboarding time (weeks→days), repeated questions to senior engineers (down). 
   Bot 3: TAD consistency score, sections missing (should trend to zero)."

"Aren't you worried about AI giving wrong answers?"
→ "Every answer has citations (source doc linked). User can verify. System 
   prompt: 'if you don't know, say so.' Guardrails block out-of-scope questions. 
   Feedback buttons: thumbs down → reviewed weekly, prompt/KB adjusted."
```
