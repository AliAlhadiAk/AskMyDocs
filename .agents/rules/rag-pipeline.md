# AskMyDocs — RAG Pipeline Rules

## Pipeline Steps (strict order)

```
1. Query Preprocessing    → sanitise input, detect prompt injection
2. Query Embedding        → convert question to vector
3. Hybrid Retrieval       → parallel vector + BM25 search
4. Result Ranking         → Reciprocal Rank Fusion
5. Prompt Construction    → inject ranked context into template
6. LLM Generation         → send prompt to selected model
7. Citation Extraction    → parse document references from LLM output
8. Response Formatting    → structure { answer, citations, sources, latency_ms }
```

## Response Contract

```json
{
  "answer": "string",
  "citations": [
    { "document": "filename", "page": 0 }
  ],
  "sources": ["chunk_id"],
  "latency_ms": 0
}
```

## Retrieval Rules

- Always perform **both** vector search and keyword search.
- Merge results using **Reciprocal Rank Fusion** (k=60).
- Return the top-K chunks (default k=5, configurable).
- Each chunk carries metadata: `documentId`, `filename`, `page`, `section`.

## Prompt Rules

- System prompt instructs the LLM to:
  - Only answer from the provided context
  - Cite sources using `[doc:filename, page:N]` notation
  - Say "I don't know" if context is insufficient
- User prompt = `question + context block`
- Maximum context window: **token budget** minus prompt overhead (configurable).

## LLM Provider Selection

- Provider is resolved from the `model` field in the request body.
- Default model: configurable via `DEFAULT_LLM_MODEL` env var.
- If no API key is configured for the resolved provider, fall back to stub.

## Security: Prompt Injection Mitigation

- Strip HTML/script tags from user input.
- Reject queries longer than `MAX_QUERY_LENGTH` (default 2000 chars).
- Wrap user question in delimiters so the LLM can distinguish it from context.
- Log suspected injection attempts.
