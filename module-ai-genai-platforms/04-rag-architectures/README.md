# RAG (Retrieval Augmented Generation) Architectures

## What It Is

```
Problem: AI models don't know YOUR company's internal data
Solution: retrieve relevant documents FIRST, then give to model with the question

Flow:
1. User asks: "What's our refund policy for enterprise customers?"
2. RETRIEVE: search internal knowledge base → find refund-policy.pdf chunk
3. AUGMENT: add the chunk to the prompt as context
4. GENERATE: model answers based on YOUR document (not training data)
```

## Architecture

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ User Query  │────→│ Embedding Model   │────→│ Vector Database  │
│ "refund     │     │ (convert to       │     │ (find similar    │
│  policy?"   │     │  vector/numbers)  │     │  documents)      │
└─────────────┘     └──────────────────┘     └────────┬────────┘
                                                       │
                                              Top 5 relevant chunks
                                                       │
                                                       ▼
                                             ┌─────────────────┐
                                             │ LLM (Claude)     │
                                             │ Prompt:          │
                                             │ "Given these     │
                                             │  documents,      │
                                             │  answer: ..."    │
                                             └─────────────────┘
```

## Components

| Component | Options | Purpose |
|-----------|---------|---------|
| Embedding Model | Titan Embeddings, Cohere | Convert text → vector (numbers) |
| Vector Database | OpenSearch, Pinecone, pgvector, Aurora | Store + search vectors |
| Chunking | Fixed (500 tokens), Semantic, Hierarchical | Split documents into searchable pieces |
| Retrieval | Semantic search, Hybrid (semantic + keyword) | Find relevant chunks |
| LLM | Claude, GPT-4 | Generate answer from retrieved context |

## Bedrock Knowledge Bases

```
AWS managed RAG:
├── Point at S3 bucket (your documents: PDFs, Word, HTML)
├── Bedrock auto-chunks, embeds, stores in vector DB
├── Vector store: OpenSearch Serverless (managed) or bring your own
├── Query: RetrieveAndGenerate API (one call does retrieval + generation)
└── Handles: ingestion, chunking, embedding, retrieval, generation

Chunking strategies:
├── Fixed-size (300 tokens): simple, may break mid-sentence
├── Semantic: splits at natural boundaries (paragraphs, sections)
├── Hierarchical: parent/child chunks (summary + detail)
└── For PDFs with tables: use advanced parsing (FM-based) for accuracy
```

## Enterprise Considerations

```
├── Access control: user should only retrieve docs they're allowed to see
│   (metadata filtering on vector search based on user's permissions)
├── Freshness: re-ingest when documents change (schedule or event-driven)
├── Evaluation: measure retrieval quality (relevance, faithfulness)
├── Cost: embedding once (ingestion) + search per query + LLM per query
└── Hallucination: model may still hallucinate even with RAG (use grounding checks)
```

## Key Interview Points

1. "RAG = retrieve relevant docs, add to prompt, model answers from YOUR data."
2. "Bedrock Knowledge Bases: managed end-to-end (S3 → embed → vector DB → query API)."
3. "Chunking strategy matters: semantic for docs, hierarchical for complex content."
4. "Access control on retrieval: users only get docs they're authorized to see."
5. "RAG reduces hallucination but doesn't eliminate it. Use grounding guardrails."
