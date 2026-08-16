# LLM End-to-End Flow (How ChatGPT / Claude Works)

## The Flow: You Type "What's the weather in Dublin?"

---

### Step 1: Tokenization (Text → Numbers)

```
You type: "What's the weather in Dublin?"

LLMs don't understand English. They understand numbers.
Tokenizer breaks text into pieces:
├── "What" → 1234
├── "'s" → 338
├── " the" → 262
├── " weather" → 8927
├── " in" → 304
├── " Dublin" → 37621
├── "?" → 30
└── Your message = [1234, 338, 262, 8927, 304, 37621, 30] (7 tokens)

Roughly: 1 token ≈ 3/4 of a word.

WHY TOKENS MATTER:
├── You PAY per token (input + output)
├── More tokens = more cost
├── "Hello" = 1 token. 10-page document = ~3000 tokens.
└── maxTokens controls cost (limits response length)
```

---

### Step 2: Context Window (What Model Can See)

```
Model receives ALL tokens at once:
├── System prompt: "You are a helpful assistant" (~50 tokens)
├── Previous messages in conversation (~2000 tokens)
├── Your new message (7 tokens)
└── TOTAL: ~2057 tokens sent to model

CONTEXT WINDOW = maximum tokens model can hold at once:
├── GPT-4: 128K tokens (~300 pages)
├── Claude Sonnet: 200K tokens (~500 pages)
└── Exceeds window → oldest messages dropped or summarized

KEY INSIGHT: model has NO MEMORY between sessions.
├── Sees ONLY what's in context window RIGHT NOW.
├── Every request: full conversation history sent again.
├── Long conversations = expensive (more tokens each time).
└── That's why COMPACTION exists.

COMPACTION:
├── Context too long → summarize older messages into shorter version
├── Keep recent in full detail
├── Lose exact wording of old messages
└── But fit within window. Conversation continues.
```

---

### Step 3: The Model Processes (The LLM Brain)

```
WHAT IT DOES:
├── Receives: [system + history + question] as tokens
├── Processes: through billions of parameters (neural network)
├── Predicts: the NEXT TOKEN most likely to follow
├── Then predicts: next one after that
├── One token at a time until done or maxTokens hit
│
├── It's PROBABILITY:
│   Input: "The capital of France is"
│   Predicts: "Paris" (99.7%) → outputs "Paris"
│   Then: "." → outputs "."
│   STOP token → done.
│
├── DOESN'T "KNOW" things. Predicts likely continuations from training.
│   ├── Trained on: internet, books, code (trillions of tokens)
│   ├── Knowledge FROZEN at training date (doesn't know today's weather)
│   └── That's why it needs TOOLS for real-time info
│
└── TEMPERATURE:
    ├── 0: always most probable token (factual, deterministic)
    ├── 1: allow randomness (creative, varied)
    └── Code/facts: low. Writing/brainstorming: higher.
```

---

### Step 4: Tool Use (When Model Needs External Data)

```
Model: "I don't know today's weather. I need a tool."

FLOW:
├── Model told (system prompt): "You have: get_weather(location)"
├── Model decides to use it
├── Model outputs: {"tool": "get_weather", "params": {"location": "Dublin"}}
├── APPLICATION intercepts (user doesn't see this)
├── APPLICATION calls actual weather API
├── API returns: {"temp": 15, "condition": "cloudy"}
├── APPLICATION sends result BACK to model
├── Model generates final response: "It's 15°C and cloudy in Dublin."
└── User sees only the final answer.

KEY: model doesn't call APIs. It TELLS the app what to call.
Model = brain. Application = hands. Tools = capabilities.
```

---

### Step 5: Detokenization (Numbers → Text)

```
Model output: [1026, 338, 5765, 220, 1314, 7107, 290, 42808, 304, 37621, 13]

Detokenizer converts back:
├── 1026 → "It"
├── 338 → "'s"
├── 5765 → " currently"
├── 1314 → "15"
├── 7107 → "°C"
├── 290 → " and"
├── 42808 → " cloudy"
├── 304 → " in"
├── 37621 → " Dublin"
├── 13 → "."
└── Final: "It's currently 15°C and cloudy in Dublin."

Same tokenizer for input and output. Reversible: text → numbers → text.
```

---

### Step 6: Streaming (Words Appear One by One)

```
Response appears WORD BY WORD, not all at once.

WHY:
├── Model generates ONE token at a time
├── Each sent to screen immediately (streaming)
├── Don't wait for full response (could be 30 seconds)
├── Feels responsive, like someone typing
└── Without streaming: blank screen for 10 seconds, then everything appears

TECHNICAL:
├── ConverseStream (Bedrock) or stream=True (OpenAI)
├── Server-sent events, one token per event
└── Client renders each as it arrives
```

---

## RAG (When Model Needs YOUR Data)

```
PROBLEM: model trained on public internet. Doesn't know YOUR company's docs.
"What's our refund policy?" → model doesn't know (not in training data)

RAG = Retrieval Augmented Generation

FLOW:
1. USER ASKS: "What's our refund policy?"

2. RETRIEVAL:
   ├── Convert question to EMBEDDING (vector of numbers = meaning)
   ├── Search VECTOR DATABASE for similar document chunks
   ├── Your docs pre-processed: split → embed → stored
   ├── Vector DB finds: "chunks with similar meaning"
   └── Returns: top 5 relevant chunks

3. AUGMENTATION:
   ├── System prompt: "Answer based on these documents:"
   ├── + retrieved chunks injected
   ├── + user question
   └── Model now has YOUR docs in context

4. GENERATION:
   ├── Model answers from YOUR docs (grounded)
   └── "Our refund policy allows returns within 30 days..."

WITHOUT RAG: hallucination (makes up plausible-sounding answer)
WITH RAG: grounded in YOUR actual documents. Accurate.
```

---

## Embeddings & Vector DB

```
EMBEDDING = text → list of numbers capturing MEANING.

"King" → [0.2, 0.8, 0.1, 0.9, ...]
"Queen" → [0.21, 0.79, 0.1, 0.88, ...]  (similar numbers = similar meaning)
"Car" → [0.9, 0.1, 0.7, 0.2, ...]  (different numbers = different meaning)

HOW SEARCH WORKS:
├── Question: "refund policy" → embedding [0.3, 0.7, ...]
├── Compare against all stored document embeddings
├── Find closest (cosine similarity)
├── "refund policy" finds "return and exchange guidelines" (same meaning, different words)
├── Traditional keyword search: MISSES this (no matching words)
└── Vector search: FINDS it (same meaning = similar vectors)

VECTOR DATABASE:
├── Stores: embeddings + original text chunks
├── Optimized: "find 5 nearest vectors to this query"
├── Options: OpenSearch, pgvector, Pinecone, Weaviate
└── AWS: Bedrock Knowledge Bases handles it all (S3 → chunk → embed → store)
```

---

## Agents (Multi-Step Autonomous Actions)

```
REGULAR CHATBOT: ask → answer. One turn.
AGENT: ask → PLAN → execute tools → check → next step → repeat until done.

EXAMPLE: "Find overdue invoices and send reminders"

├── Step 1: thinks "need overdue invoices" → calls query_invoices(status="overdue")
├── Step 2: gets 5 invoices → thinks "need customer emails"
├── Step 3: calls get_customer(id=X) × 5 → gets emails
├── Step 4: thinks "send reminders" → calls send_email() × 5
├── Step 5: "Done. Sent 5 reminders."
└── 11 tool calls. Autonomous. User saw only the final summary.

DIFFERENCE FROM SIMPLE TOOL USE:
├── Tool use: ONE tool call, return answer. Single step.
├── Agent: LOOPS. Plan → act → observe → repeat. Multi-step.
├── Agent decides when to stop (goal achieved or can't proceed)
└── Risk: loop forever. That's why: max iterations + token budget.
```

---

## Complete Flow Diagram

```
YOU TYPE: "What's our refund policy for electronics over $500?"

1. TOKENIZATION: text → numbers

2. CONTEXT ASSEMBLY: system prompt + history + your message (must fit window)

3. RAG (if configured): question → embedding → vector search → inject doc chunks

4. MODEL PROCESSES: full context → neural network → predicts tokens one by one

5. TOOL USE (if needed): model requests tool call → app executes → result fed back

6. DETOKENIZATION: output token IDs → readable text

7. STREAMING: each token sent to screen as generated

8. YOU SEE: grounded answer from your actual docs
```

---

## Quick Reference

```
TERM                WHAT                                     WHERE IN FLOW
Token               Text piece as number                     Input + output (you pay)
Tokenization        Text → numbers                           Step 1
Detokenization      Numbers → text                           Step 5
Context window      Max tokens model sees at once             Step 2 (limit)
Context             Everything sent to model                  Step 2
Compaction          Summarize old to fit window               When context grows
LLM                 Neural network predicting tokens          Step 3
Temperature         Creativity (0=factual, 1=creative)        Step 3
maxTokens           Limit output length (cost control)        Step 3
Embedding           Text → vector (meaning as numbers)        RAG search
Vector DB           Store + search embeddings                 RAG retrieval
RAG                 Search docs → inject → grounded answer    Before model
Tool                Function model can ask to call            Step 4
Agent               Multi-step loop: plan → act → observe     Autonomous
Streaming           Tokens sent one-by-one to screen          Step 6
Hallucination       Model invents facts                       Without RAG
Guardrails          Filter input/output                       Before/after model
```

---

## Why This Matters for Your Role

```
YOU DON'T BUILD THE MODEL. You architect the PLATFORM:
├── Context management: compaction, summarization for efficiency
├── RAG pipeline: S3 → chunk → embed → vector DB → retrieval
├── Tool governance: which tools, who uses them, audit
├── Agent boundaries: max steps, budget, human approval for destructive
├── Cost: maxTokens, model selection (Haiku vs Sonnet), prompt caching
├── Security: PII filtered (guardrails), PrivateLink (no internet)
├── Observability: tokens per team, latency, guardrail triggers
└── Access: IAM, rate limits, tiered model access
```
