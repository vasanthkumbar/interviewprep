# Question: "How do you stay current with technology? How do you evaluate emerging tech?"

**Also answers:**
- "How do you decide what technologies to adopt?"
- "How do you balance innovation with stability?"
- "What's on your technology radar?"
- "How do you bring new technology to the organisation?"

---

## QUICK RECAP (Glance Before Interview)

```
├── Hands-on first, opinions second (install it, build with it, THEN evaluate)
├── 4 filters: solves real problem? operationally mature? fits ecosystem? can POC?
├── Example: installed 3 AI tools, used 2 weeks each, built comparison matrix
├── Share: reference architectures, brown bags, technology radar
├── Current: MCP Phase 2, AgentCore, VPC Lattice (all assess stage)
└── Principle: "curious + hands-on, but filter for enterprise readiness"
```

---

## 5-MINUTE ANSWER

> "I'll be honest - in this field, if you're not actively learning, you're falling behind in months, not years. Especially now with AI moving as fast as it is. Let me tell you how I approach it practically.
>
> **Daily habits.** I follow AWS announcements - What's New feed, re:Invent sessions, blog posts. I'm in a few communities - infrastructure-focused Slack groups, Reddit r/aws, LinkedIn where practitioners share real experiences, not just marketing. But I don't just READ - I build. When Bedrock launched Knowledge Bases, I didn't read a whitepaper and present it to leadership. I built a working Confluence bot in a week. When Kiro came out, I installed it and used it daily for two weeks before forming an opinion. Hands-on is non-negotiable. You can't evaluate technology from a slide deck.
>
> **How I evaluate for the enterprise.** There's a difference between 'interesting technology' and 'enterprise-ready technology.' I have a simple filter. First: does it solve a real problem we have today? Not theoretical - actual pain that teams are experiencing. If nobody's asking for it, it's a solution looking for a problem.
>
> Second: is it operationally mature? Can I get PrivateLink? Is there SSO integration? What's the SLA? Are there enterprise controls - audit trail, guardrails, cost attribution? Lots of tools are great for a single developer but fall apart at 5000 users with compliance requirements. That's where Cursor fell out of our evaluation - brilliant tool, no enterprise governance.
>
> Third: does it fit our ecosystem? We're AWS-primary. Adding a new cloud provider or vendor relationship for one capability - that has to clear a high bar. The integration cost, the identity management, the networking, the billing - all that overhead needs to be justified by significant value.
>
> Fourth: can I prove it with a POC before committing? I never recommend technology I haven't built something with. The Confluence bot was my proof that Bedrock works at enterprise level. The Kiro pilot was my proof that developer AI assistance delivers value. POC first, decision second, rollout third.
>
> **Recent example.** When the AI coding assistant space exploded - GitHub Copilot, Kiro, Cursor, Amazon Q - leadership asked 'what should we do?' I didn't form an opinion from analyst reports. I installed three of them. Used each for two weeks. Built a comparison matrix against our specific requirements: PrivateLink, SSO, guardrails, cost at scale, model choice. That hands-on evaluation is what gave me credibility when I presented to the VP. I could answer any question because I'd used them all, not just read about them.
>
> **How I bring it to the organisation.** I don't just learn for myself. I publish reference architectures on our internal wiki. I run brown-bag sessions: 'here's what I tested, here's what's enterprise-ready, here's what's not yet.' I maintain a technology radar - a simple page that categorises technologies into: adopt (proven, use it), trial (POC stage, limited use), assess (watching, not ready), hold (don't use, doesn't fit). Teams check this before making technology choices. It prevents 50 teams each evaluating the same thing independently.
>
> **What I'm looking at right now.** MCP protocol for connecting AI to internal tools - we're planning Phase 2 of our Kiro rollout with MCP servers for Jira, Confluence, and our internal APIs. Bedrock AgentCore for deploying autonomous AI agents with governance. And infrastructure-side: VPC Lattice for service-to-service networking as a potential simplification over our current TGW + service mesh pattern. All at 'assess' stage - I'm reading, experimenting, but not recommending to production until I've validated.
>
> **The principle:** stay curious, stay hands-on, but filter ruthlessly for enterprise readiness. Not everything new belongs in production. My job is to tell leadership: 'this is ready and here's the proof' or 'this is interesting but not yet - here's what's missing.' Both are valuable answers."

---

## STRUCTURE TO REMEMBER

```
1. DAILY: follow announcements, communities, but HANDS-ON is key
2. FILTER (4 criteria):
   - Solves real problem we have today?
   - Operationally mature? (PrivateLink, SSO, SLA, audit)
   - Fits ecosystem? (AWS-primary, avoid new vendors without justification)
   - Can I POC it before committing?
3. EXAMPLE: AI tools evaluation (installed 3, used 2 weeks each, built matrix)
4. SHARING: reference architectures, brown bags, technology radar
5. CURRENT: MCP Phase 2, AgentCore, VPC Lattice (all "assess" stage)
6. PRINCIPLE: "curious + hands-on, but filter for enterprise readiness"
```

---

## FOLLOW-UP Q&A

```
"How do you decide when something is ready for production?"
→ "When I can answer: PrivateLink? SSO? Audit? SLA? And I've run a POC 
   that proves it works for OUR use case, not just a demo. 
   If I can't answer those: it's not ready."

"How do you balance innovation with stability?"
→ "Pilot with small group, prove value, then expand. Never experiment 
   on production. Always: what's the rollback if it fails? If no clean 
   rollback, not ready for enterprise."

"What's on your radar that excites you?"
→ "MCP - connecting AI to internal tools via standard protocol. 
   AgentCore - governed autonomous agents. VPC Lattice - potential 
   to simplify service networking. All assess stage."

"How do you prevent shiny-object syndrome?"
→ "The filter: does it solve a real problem TODAY? If cool but nobody's 
   asking for it, stays on radar. Prioritise what delivers value this 
   quarter, not what's trending."
```
