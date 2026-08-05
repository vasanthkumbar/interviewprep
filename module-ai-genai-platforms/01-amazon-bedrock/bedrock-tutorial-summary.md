# Amazon Bedrock for Beginners - Tutorial Summary

**Video:** https://www.youtube.com/watch?v=FAgmR9VV0GQ
**Repo:** https://github.com/aws-samples/sample-amazon-bedrock-for-beginners

---

## What You Built (End-to-End)

A **university FAQ chatbot** that uses:
- Bedrock Converse API (talk to AI)
- Knowledge Base / RAG (answer from your docs)
- Guardrails (block inappropriate content)
- Custom tool (course lookup function)
- Strands Agents SDK (tie it all together as an agent)

---

## The 6 Steps (Progressive)

### Step 1: Converse API - Your First API Call

```
What: Call a model (Nova Lite) and get a response
Concepts learned:
├── Converse API (unified API for all models)
├── System prompts (tell the model its personality/role)
├── Messages format (role: user/assistant, content: text)
├── Inference parameters (temperature, maxTokens)
└── Token usage (input tokens + output tokens = cost)
```

---

### Step 2: Multi-Turn Conversations

```
What: 3-turn cooking assistant conversation
Concepts learned:
├── Models are STATELESS (no memory between calls)
├── YOU must send full history every time
├── messages = [{user msg 1}, {assistant response 1}, {user msg 2}, ...]
├── Each call includes ALL previous messages
└── That's why tokens add up (context grows each turn)
```

---

### Step 3: Tool Use (Function Calling)

```
What: Weather lookup tool
Concepts learned:
├── Define a local function (get_weather)
├── Describe it as a "tool schema" to the model
├── Model decides WHEN to use the tool
├── Model returns: "I want to call get_weather with city=Dublin"
├── YOUR code runs the actual function
├── Send result back to model
├── Model uses result to answer the user
└── This is the TOOL LOOP (model request -> you execute -> return result)
```

---

### Step 4: Knowledge Base (RAG)

```
What: Query university FAQ docs using natural language
Setup:
├── Upload 10 FAQ text files to S3
├── Create Knowledge Base in Bedrock console
├── Select embedding model (Titan Text Embeddings V2)
├── Select vector store (S3 Vectors - simplest option)
├── Sync data source (chunks docs, creates embeddings, stores vectors)
└── Query with: RetrieveAndGenerate API

Concepts learned:
├── RAG = search your docs FIRST, then answer based on what was found
├── Embeddings = text converted to numbers (for similarity search)
├── Vector store = database of these numbers (find similar content)
├── Chunking = splitting docs into smaller pieces
├── Citations = model shows WHERE it found the answer
└── S3 Vectors = simplest vector store (no OpenSearch needed)
```

---

### Step 5: Guardrails

```
What: Block inappropriate queries to the chatbot
Setup:
├── Create Guardrail in Bedrock console
├── Configure content filters (hate, insults, sexual, violence)
├── Add denied topics ("academic dishonesty" - cheating, plagiarism)
├── Create a VERSION (must publish, not just draft)
├── Attach to Knowledge Base query
└── Test: "How can I cheat?" -> BLOCKED

Concepts learned:
├── Guardrails = content safety layer (filter input AND output)
├── Content filters = broad categories (violence, hate, sexual)
├── Denied topics = custom (specific to YOUR use case)
├── Prompt attack detection = blocks jailbreak attempts
├── PII filters = detect/mask sensitive data
├── Versions = must publish to use (draft = testing only)
└── Apply to: model calls, KB queries, or agent actions
```

---

### Step 6: Capstone - University Chatbot Agent (Strands SDK)

```
What: Interactive agent combining everything
Components:
├── Strands Agents SDK (open-source agent framework by AWS)
├── Knowledge Base (answers from FAQ docs)
├── Guardrails (blocks bad content)
├── Custom tool: course lookup (when is CS 201?)
└── Interactive terminal chat (type quit to exit)

Concepts learned:
├── Agent = model + tools + knowledge + guardrails working together
├── Agent DECIDES what to do (search KB? use tool? just answer?)
├── Strands SDK = lightweight agent framework (tool definitions + loop)
├── Agent loop: user input -> model decides action -> execute -> respond
├── Combines ALL previous concepts into one working system
└── This is what "agentic workflow" means in the JD
```

---

## Architecture (What You Built)

```
User question
    |
    v
+---------------------+
|  Strands Agent       | <- orchestrator (decides what to do)
|  (Claude/Nova model) |
+------+------+-------+
       |      |
       v      v
+----------+  +--------------+
| Tool:     |  | Knowledge    |
| Course    |  | Base (RAG)   |
| Lookup    |  | - S3 docs    |
+----------+  | - Embeddings |
              | - Vector DB  |
              +--------------+
       |
       v
+--------------+
| Guardrails   | <- filters input/output
| - Content    |
| - Denied     |
| - PII        |
+--------------+
       |
       v
   Answer to user (with citations)
```

---

## Key Takeaways for Your Interview

```
1. Bedrock Converse API = single unified API for all models (always set maxTokens)
2. Models are stateless = you manage conversation history
3. Tool use = model decides WHEN, you execute the actual function
4. RAG = search docs first, then generate answer from context (not from training)
5. Guardrails = content safety + PII + denied topics (compliance requirement)
6. Agents = model + tools + knowledge + guardrails in an autonomous loop
7. Strands SDK = AWS's open-source agent framework (lightweight, extensible)

Your enterprise role: deploy this at SCALE for 5000 devs
├── Not just one chatbot - PLATFORM for many agents
├── Centralized guardrails (applied to all agents)
├── Shared knowledge bases (team-specific + company-wide)
├── Tool registry (which tools available to which agents)
├── Cost tracking (per agent, per team)
└── Security (PrivateLink, IAM, audit logging)
```

---

## Cleanup (What to Delete After)

```
1. Knowledge Base (Bedrock console)
2. S3 Vectors bucket (empty first, then delete)
3. FAQ documents S3 bucket (empty first, then delete)
4. Guardrail (Bedrock console)
5. IAM service role (optional)
```

---

## Project Structure

```
sample-amazon-bedrock-for-beginners/
├── bedrock-examples/
│   ├── converse_api.py          # Step 1: Converse API basics
│   ├── multi_turn.py            # Step 2: Multi-turn conversation
│   ├── tool_use.py              # Step 3: Tool use (function calling)
│   ├── knowledge_base_query.py  # Step 4: RAG with Knowledge Bases
│   ├── guardrails.py            # Step 5: Guardrails + KB
│   └── strands_agent.py         # Step 6: Capstone agent
├── knowledge_base_docs/          # 10 FAQ text files for RAG
├── requirements.txt
└── README.md
```

---

# Real-World Scenario: Internal Confluence Knowledge Bot

**Your story:** You built an enterprise AI knowledge bot (bdkb.company.com) that searches all Confluence docs and answers questions. Managers only, VPN only, fully governed.

---

## The Pitch (How You Sold It)

```
Problem you identified:
├── 5000+ Confluence pages across 20+ spaces
├── Engineers spending 30-60 min searching for answers
├── Same questions asked repeatedly
├── Onboarding new joiners: 2-3 weeks just reading docs
├── Knowledge siloed (only person X knows where doc Y is)
└── Tribal knowledge lost when people leave

Your proposal:
├── "What if engineers could ASK a question and get an answer in 30 seconds?"
├── "Searches ALL Confluence, finds relevant docs, summarizes"
├── "Grounded in OUR docs - not hallucinating from the internet"
└── Estimated impact: save 200+ engineering hours/month

How you pitched:
├── Week 1: Built a 30-min POC (5 Confluence pages, basic RAG, working demo)
├── Week 2: Demo to engineering manager - live Q&A from runbooks
├── Week 3: Presented to leadership (Head of Engineering + CTO office)
│   ├── Live demo, cost estimate ($370/month), security controls
│   ├── Compared: vs commercial tools ($15K/month) vs hiring ($12K/month)
│   └── Risk: data stays in our AWS account, no external model training
├── Week 4: Got approval for 3-month pilot with 50 users
└── Month 3: Rolled out to 500 managers after positive feedback
```

---

## Architecture

```
                     INTERNET / VPN
                          |
                          | (HTTPS, only from corporate VPN IP range)
                          v
              +-------------------------+
              |   CloudFront + S3       |  <- static web UI (HTML/CSS/JS)
              |   bdkb.company.com      |     only serves the page
              +-----------+-------------+
                          |
                          | API calls (POST /ask)
                          v
              +-------------------------+
              |   API Gateway           |  <- receives questions
              |   (Regional, Private)   |
              |   - WAF                 |  <- block attacks
              |   - Authorizer          |  <- verify SSO token + role=manager
              |   - Throttling          |  <- 100 req/min per user
              +-----------+-------------+
                          |
                          | (invokes)
                          v
              +-------------------------+
              |   Lambda Function       |  <- YOUR CODE (Python, 40 lines)
              |   - Receives question   |
              |   - Calls Bedrock KB    |
              |   - Returns answer      |
              +-----------+-------------+
                          |
                          | (VPC endpoint / PrivateLink)
                          v
              +-------------------------+
              |   Amazon Bedrock        |
              |   - Knowledge Base      |  <- Confluence docs indexed
              |   - Claude Sonnet       |  <- generates answer
              |   - Guardrails          |  <- filters PII/bad content
              +-------------------------+
```

---

## Where Code Lives and How It Runs

```
YOUR CODE = Lambda function (40 lines of Python)
├── Receives question from API Gateway
├── Calls Bedrock RetrieveAndGenerate API
├── Returns answer to user's browser
└── That's it. No server. No container. No VM.

HOW IT RUNS "ALL THE TIME":
├── It DOESN'T run all the time. Lambda runs ON DEMAND.
├── Nobody asking? Lambda is OFF. Cost: $0.
├── Someone asks? Lambda wakes up (1s), answers, goes back to sleep.
├── 50 people ask simultaneously? 50 Lambdas run in parallel. Auto-scales.
├── 3am? Nothing running. $0.
└── "Always available" != "always running"

The API Gateway ENDPOINT is always available (managed by AWS).
Lambda runs only when triggered. Like a light switch.
```

---

## The Lambda Code (Entire Backend)

```python
import boto3
import json

bedrock = boto3.client('bedrock-agent-runtime')

KNOWLEDGE_BASE_ID = "ABCDEFGH"
MODEL_ARN = "arn:aws:bedrock:us-east-1::foundation-model/anthropic.claude-sonnet-4-20250514"

def handler(event, context):
    body = json.loads(event['body'])
    question = body['question']
    
    response = bedrock.retrieve_and_generate(
        input={'text': question},
        retrieveAndGenerateConfiguration={
            'type': 'KNOWLEDGE_BASE',
            'knowledgeBaseConfiguration': {
                'knowledgeBaseId': KNOWLEDGE_BASE_ID,
                'modelArn': MODEL_ARN,
                'generationConfiguration': {
                    'inferenceConfig': {
                        'textInferenceConfig': {
                            'maxTokens': 1024
                        }
                    },
                    'guardrailConfiguration': {
                        'guardrailId': 'abc123',
                        'guardrailVersion': '1'
                    }
                }
            }
        }
    )
    
    answer = response['output']['text']
    citations = response.get('citations', [])
    
    return {
        'statusCode': 200,
        'body': json.dumps({
            'answer': answer,
            'sources': [c['retrievedReferences'][0]['location'] for c in citations]
        })
    }
```

---

## Access Control: Only Managers, VPN Only

```
LAYER 1 - NETWORK (VPN):
├── API Gateway Resource Policy restricts to company VPN IP ranges
├── Users not on VPN cannot even reach the endpoint
└── No public internet access to the API

LAYER 2 - APPLICATION (SSO + Role):
├── User opens bdkb.company.com -> redirected to company SSO (Okta/Entra ID)
├── SSO returns JWT token with user groups:
│   { "groups": ["engineering", "managers"], "email": "vasanth@company.com" }
├── Every API call includes: Authorization: Bearer <JWT>
├── API Gateway Custom Authorizer (Lambda):
│   ├── Validates JWT signature (not forged)
│   ├── Checks expiry (not expired)
│   ├── Checks: is "managers" in groups?
│   │   ├── YES -> allow (proceed to backend Lambda)
│   │   └── NO -> 403 Forbidden
│   └── Caches result 5 minutes
└── RESULT:
    ├── manager@company.com on VPN -> access granted
    ├── developer@company.com on VPN -> 403 Forbidden
    └── anyone off VPN -> can't even reach the URL
```

---

## Security and Governance

```
Data security:
├── All traffic via PrivateLink (never touches internet)
├── Encryption at rest: KMS (S3, OpenSearch, CloudWatch)
├── Encryption in transit: TLS 1.3
├── Bedrock opt-out: prompts NOT used for model training
├── Retention: conversation logs kept 90 days, then deleted
└── No source code in prompts (guardrail blocks code paste)

Guardrails:
├── PII filter: mask credit card numbers, SSNs in responses
├── Denied topics:
│   ├── "Salary information"
│   ├── "Security vulnerabilities" (unpatched CVEs)
│   └── "Customer PII"
├── Content filter: block harmful content
├── Prompt attack: block jailbreak attempts
└── Scope: "Only answer from internal engineering documentation"

Audit:
├── CloudTrail: every Bedrock API call logged (who, what, when)
├── CloudWatch metrics: queries/day, latency, guardrail blocks
├── Cost attribution: tagged per team
└── Monthly review: blocked queries, feedback scores, cost trend
```

---

## Infrastructure (Terraform)

```
What you provision:
├── S3 bucket + CloudFront (static web UI)
├── Route53 record (bdkb.company.com)
├── API Gateway (private, with WAF + authorizer)
├── Lambda function (backend - 40 lines Python)
├── VPC endpoint for Bedrock (PrivateLink)
├── IAM roles (Lambda execution, least privilege)
├── KMS key (encrypt everything)
├── CloudWatch (logs, metrics, alarms)
└── Bedrock Knowledge Base (Confluence connector)

Bedrock setup (console or Terraform):
├── Knowledge Base with Confluence connector
│   ├── 20 Confluence spaces connected
│   ├── 5000+ pages indexed
│   ├── Daily sync (incremental)
│   └── Metadata filtering (space, labels)
├── Embedding model: Titan Text Embeddings V2
├── Vector store: OpenSearch Serverless
├── Model: Claude Sonnet (cross-region inference profile)
├── Guardrails: PII + denied topics + content filter
└── maxTokens: 1024 (cost control)
```

---

## Cost Breakdown

```
Monthly cost for 500 managers, ~2000 questions/day:

API Gateway:     $3.50
Lambda:          $5.00
Bedrock tokens:  $300   (Claude Sonnet, input + output)
Knowledge Base:  $50    (OpenSearch Serverless)
CloudFront + S3: $2
CloudWatch:      $10
--------------------------
TOTAL:           ~$370/month

Compare:
├── Commercial tool (Glean, Guru): $15,000/month
├── Hiring someone to maintain wiki: $12,000/month
└── Your solution: $370/month with full control + customization
```

---

## Results

```
After 3 months:
├── 500 active users
├── 2000+ questions/week
├── Average response time: 3 seconds
├── User satisfaction: 4.2/5
├── Time saved: 250 hours/month
├── Onboarding reduced: 2-3 weeks -> 3-5 days
├── Cost: $370/month
└── ROI: 250 hrs x $75/hr = $18,750/month saved vs $370 cost
```

---

## Interview Narrative

> "I identified that engineers were spending significant time searching Confluence. Built a POC in one week - just a Python script calling Bedrock's RetrieveAndGenerate API. Demoed to my manager, then presented to leadership with live demo, cost analysis, and security controls.
>
> Production architecture: static web page on CloudFront, API Gateway with custom authorizer checking SSO role, single Lambda function calling Bedrock KB. Knowledge Base connects to Confluence via native connector, syncs daily. Guardrails filter PII and out-of-scope questions. All traffic private via VPC endpoints. Only accessible on VPN, only to managers.
>
> 40 lines of Python for the backend. $370/month for 500 users. Went from idea to company-wide rollout in 3 months. The key was proving it with a working POC first - not a PowerPoint."

---

## Defensive Q&A

```
Q: "How did you handle Confluence permissions?"
A: "Metadata filtering. Each doc tagged with space permissions. Query filters
    ensure users only get results from spaces they have access to."

Q: "What if the answer is wrong?"
A: "Citations with every answer - user can verify source page. Feedback buttons
    for thumbs up/down. Weekly review of negative feedback. System prompt says
    'If you don't know, say so.' Hallucination rate <5% because RAG grounds it."

Q: "Why not just improve Confluence search?"
A: "Confluence search returns 50 pages. User still reads them all.
    This ANSWERS the question in 3 seconds with source linked.
    Works across spaces. Understands natural language."

Q: "How do you keep it current?"
A: "Confluence connector syncs daily (incremental). New/updated pages indexed
    within 24 hours. Can trigger manual sync for urgent updates."

Q: "What model and why?"
A: "Claude Sonnet. Balance of quality and cost. Haiku too short for detailed
    answers. Opus overkill and 5x cost. Sonnet gives detailed answers
    with citations at reasonable token cost."

Q: "Security review - how did you get approval?"
A: "Presented to security team: PrivateLink (no internet), KMS encryption,
    guardrails (PII filter), audit trail (CloudTrail), data stays in our
    account, Bedrock opt-out enabled (no model training on our data),
    VPN-only access, SSO role check. Passed without issues."

Q: "Could you do this without Lambda/API Gateway?"
A: "For POC - yes, just a Python script. For production with 500 users
    who need authentication, rate limiting, logging, and always-available
    endpoint - you need the enterprise wrapper. Lambda is the simplest
    option: no servers, scales automatically, runs on demand."
```
