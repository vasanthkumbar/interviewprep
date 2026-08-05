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
