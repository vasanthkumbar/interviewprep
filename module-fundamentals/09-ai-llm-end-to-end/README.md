# LLM End-to-End Flow (How ChatGPT / Claude Works)

> **PLACEHOLDER** - Review and commit what you need.

## Topics Covered:
- Tokenization (text → numbers)
- Context window (what model sees, limits)
- Compaction (summarize old messages to fit)
- The model processes (predicts next token, probability)
- Tool use (model asks to call function, app executes)
- Detokenization (numbers → text)
- Streaming (token by token to screen)
- RAG flow (retrieve docs → inject into context → grounded answer)
- Embeddings (text → vector representing meaning)
- Vector DB (store + search embeddings by similarity)
- Agents (multi-step loop: plan → act → observe → repeat)
- Temperature, maxTokens, hallucination
- Complete flow diagram: type → tokenize → context → model → tools → detokenize → stream → display
