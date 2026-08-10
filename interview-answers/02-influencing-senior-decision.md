# Question: "Tell me about influencing a technology decision at senior level"

**Also answers:**
- "How do you influence without direct authority?"
- "Tell me about a strategic recommendation you made"
- "How do you work with VP/Director level stakeholders?"
- "Tell me about evaluating technology options for the enterprise"

---

## QUICK RECAP (Glance Before Interview)

```
├── VP wanted AI tools for 5000 developers
├── Director pulled you in as technical lead
├── Three decisions: developer tool (Kiro), build platform (Bedrock), M365 Copilot (deferred)
├── Built POC first (Confluence bot), found SharePoint risk nobody else flagged
├── Presented to VP with live demo + data. Approved.
├── Key: "POC first, vendors second. Show don't tell. Data not opinion."
```

---

## 5-MINUTE ANSWER

> "The clearest example is the enterprise AI tooling strategy I led recently. This impacted the entire engineering organisation - about 5000 developers.
>
> The context: our VP of Engineering wanted AI productivity tools for developers. Every company is looking at this. The Director of Platform Engineering pulled me in as the technical lead for the evaluation. My job: assess options, build POCs, present a recommendation. The decision was theirs to make - but the technical recommendation was mine to shape.
>
> I had three separate decisions to frame. First: what do developers use daily for coding assistance - GitHub Copilot, Kiro, or Cursor? Second: what do we build custom AI tools on - Bedrock, Azure OpenAI, or self-hosted? Third: what about M365 Copilot that some stakeholders were asking for? Each needed its own reasoning.
>
> First thing I did was form my own opinion before talking to any vendor. Spent two weeks hands-on. Built a working POC on Bedrock - a Confluence knowledge bot using RAG. Our engineers were spending 30-60 minutes searching for answers across 5000 Confluence pages. I built a bot that answers in 3 seconds with citations. That proved: Bedrock works for enterprise use, guardrails enforce our compliance rules, cost is predictable. Then I tested Kiro for code assistance - installed it, used it daily, understood the MCP connections, the CLI mode for infrastructure work. Read Copilot deployment guides and security docs. I wanted to understand everything before any vendor framed my thinking.
>
> Then I engaged vendors. AWS account team for deep-dives on Kiro and Bedrock. Microsoft rep for Copilot enterprise pricing and deployment requirements. Sent each our standard security questionnaire: where is data processed, encryption model, SOC2 reports, how does it integrate with our identity.
>
> For developer coding tools, the comparison was clear. GitHub Copilot: mature product - multi-model now, MCP support added recently. But two things it still can't do. One: no PrivateLink - source code traverses GitHub servers over the internet, no VPC endpoint option. For a payments company, that's a non-starter. Two: it only sees your current file or project - no deep enterprise context. It doesn't understand our internal APIs, architecture patterns, or code policies. Cursor: great for individuals but no enterprise controls - no SSO, no guardrails, no audit trail. Can't govern at 5000 users. Kiro: AWS-native, PrivateLink so source code stays on our private network. Deep enterprise context - connects to our internal repos, knowledge bases, and APIs. Claude models for code and architecture reasoning. Explains its logic with task summaries rather than just dropping snippets. CLI mode for infrastructure conversation. Production-ready output that needs less rework. Fits everything we already have with least friction and most control.
>
> For the build platform, even simpler. We're AWS-primary. Bedrock is native - same IAM, same networking, same billing, same audit trail. Multi-model: Claude today, switch if needed tomorrow. Guardrails built in for PCI content rules. Azure OpenAI would mean adding a second cloud provider just for one API - complexity not justified. Self-hosted: model quality too low, GPU management isn't our competency.
>
> Then M365 Copilot - and this is where I found a risk nobody had flagged. When I ran the Copilot Readiness report, I discovered 47 SharePoint sites shared with 'Everyone except external'. Architecture documents, security designs, HR content - accessible org-wide because permissions accumulated over years. Nobody noticed because nobody searched across everything at once. Copilot would. That's a data exposure risk. On top of that: $30 per user times 5000 is $1.8M a year, it's locked to GPT-4 with no model flexibility, and its strength is Office productivity - Word, Teams, Outlook - not coding, which is what our developers actually need. So: wrong audience, governance not ready, cost not justified, model locked.
>
> I presented to the Director first - one-on-one, walked through the reasoning and the POC. She agreed. We jointly presented to the VP: 30-minute session. I showed a live demo of the Confluence bot answering real questions from our docs in 3 seconds with citations. Showed the cost comparison. Showed the SharePoint risk with specific numbers - 47 overshared sites. The live demo landed harder than any slide.
>
> Recommendation: Kiro for developer coding assistance, Bedrock as the enterprise AI platform for custom tools, Copilot deferred until data governance matures. VP approved. Budget allocated.
>
> I then led the technical rollout. Phased: 50-person pilot with guardrails from day one. SSO via Identity Center, AD group controls access, PrivateLink configured, pre-prompt scanning for secrets, rate limiting for cost control. Confluence bot live serving 200 managers at $370 a month - versus $15,000 if we'd gone Copilot for the same user base.
>
> The thing I learned: influence at VP level isn't about having the strongest technical opinion. It's about bringing data. Cost projections. Risk quantification. A working POC they can see and touch. When the VP saw a live demo answering questions from our Confluence in real time - that was the moment the decision was made. Show, don't tell."

---

## ARCHITECTURE VISUAL

```
KIRO (managed SaaS - you configure, AWS runs):

Developer laptop (IDE / CLI)
       |
       | source code sent to AI for suggestions
       v
+------------------+
| VPN              | <- developer must be on corporate network
+--------+---------+
         v
+------------------+
| VPC Endpoint     | <- PrivateLink (traffic never hits internet)
| (PrivateLink)    | <- you create this in your VPC
+--------+---------+
         v
+------------------+
| Kiro Service     | <- AWS-managed (you dont build anything here)
| (AWS-hosted)     | <- handles: model calls, guardrails, rate limits
|                  | <- auth: SSO (Entra ID) configured in Kiro admin
|                  | <- guardrails: Bedrock guardrails (configured by you)
|                  | <- rate limits: Kiro admin settings
+------------------+
         |
         v
    Response back to developer

YOUR INFRA: VPC endpoint only. Everything else is AWS-managed.


---


Confluence Bot (custom tool YOU built end-to-end):

User (browser) -> bdkb.company.com (VPN only)
       |
       v
+------------------+
| CloudFront + S3  | <- static web UI (you built)
+--------+---------+
         v
+------------------+
| API Gateway      | <- YOUR entry point (you built)
| (private, VPN)   | <- SSO authorizer (manager role check)
|                  | <- rate limiting (100 req/min)
+--------+---------+
         v
+------------------+
| Lambda (40 lines)| <- YOUR code (calls Bedrock)
+--------+---------+
         v
+------------------+
| Bedrock KB       | <- Confluence connector (syncs daily)
| + Claude Sonnet  | <- generates answer with citations
| + Guardrails     | <- PII filter, denied topics (you configured)
+------------------+

YOUR INFRA: all of it. You built the full stack.


---


KEY DIFFERENCE:
- Kiro: you set up VPC endpoint + SSO + admin config. AWS runs the service.
- Confluence bot: you built everything (API GW, Lambda, Bedrock calls, auth).
- Dont confuse them. API Gateway is NOT in front of Kiro.
```

## FOLLOW-UP Q&A

```
"What if VP insisted on Copilot?"
-> "Fine, but here are prerequisites: 6-8 week SharePoint audit. 
   Here's the project plan. I present risks, leadership decides with eyes open."

"How did you handle Microsoft relationship?"
-> "Professionally. Copilot deferred, not rejected. Told rep: may enable for 
   business users once governance matures. No burned bridges."

"What if Kiro doesn't work out?"
-> "That's why we pilot 50 first. If fails: haven't committed at scale. 
   MCP integrations are standard protocol - portable to other tools."

"How did security respond?"
-> "They were allies. PrivateLink, pre-prompt scanning, opt-out of model 
   training, CloudTrail audit. Addressed their concerns before they raised them."

"Why not just use GitHub Copilot - it's more mature?"
-> "Maturity isn't the only criteria. No PrivateLink (source code on internet), 
   no PrivateLink (source code on internet), no enterprise context awareness, 
   adds Microsoft dependency. Kiro understands our internal systems, explains its reasoning, and keeps traffic private. Better fit."
```

---

## DECISIONS SUMMARY TABLE

```
| Decision               | Options                          | Chose      | Why                                              |
|------------------------|----------------------------------|------------|--------------------------------------------------|
| Developer coding tool  | GitHub Copilot, Kiro, Cursor     | Kiro       | PrivateLink, enterprise context, CLI, AWS-native, no new vendor |
| Custom AI platform     | Bedrock, Azure OpenAI, self-host | Bedrock    | AWS-primary, multi-model, guardrails, same IAM   |
| M365 Copilot           | Enable now vs defer              | Deferred   | Wrong audience, SharePoint risk, $1.8M, model lock |
```

---

## COPILOT DEFERRAL REASONS (4 points)

```
1. Wrong audience: developers need code assistance, not Office productivity
2. SharePoint permissions: 47 overshared sites, 6-8 weeks remediation needed
3. Cost: $1.8M/year, can't justify vs Kiro at fraction of cost
4. Model lock-in: GPT-4 only, can't choose. Kiro/Bedrock = multi-model, we control
```
