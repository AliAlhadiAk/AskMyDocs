# AskMyDocs — Infrastructure Rules

## Environment Variables (all required vars must appear in `.env.example`)

| Variable | Description | Default |
|----------|-------------|---------|
| `PORT` | Server port | `3000` |
| `JWT_SECRET` | JWT signing secret | — |
| `JWT_EXPIRATION` | Token TTL | `1h` |
| `QDRANT_URL` | Qdrant gRPC/REST endpoint | `http://localhost:6333` |
| `QDRANT_COLLECTION` | Collection name | `askmydocs` |
| `ELASTICSEARCH_URL` | ES node URL | `http://localhost:9200` |
| `REDIS_URL` | Redis connection string | `redis://localhost:6379` |
| `OPENAI_API_KEY` | OpenAI key | — |
| `ANTHROPIC_API_KEY` | Anthropic key | — |
| `GOOGLE_API_KEY` | Google Gemini key | — |
| `DEFAULT_LLM_MODEL` | Fallback model ID | `gpt-4o` |
| `EMBEDDING_MODEL` | Embedding model | `text-embedding-3-small` |
| `CHUNK_SIZE` | Max chunk chars | `512` |
| `CHUNK_OVERLAP` | Overlap chars | `64` |
| `RETRIEVAL_TOP_K` | Number of chunks to retrieve | `5` |
| `RATE_LIMIT_TTL` | Rate limit window (seconds) | `60` |
| `RATE_LIMIT_MAX` | Max requests per window | `20` |

## Docker

- Multi-stage Dockerfile: `build` → `production`.
- Base image: `node:20-alpine`.
- `docker-compose.yml` must include: app, Qdrant, Elasticsearch, Redis.

## External Service Adapters

- Every external service call MUST go through an Adapter class.
- Adapters MUST implement a domain interface.
- Adapters handle retries, timeouts, and error mapping.
- Never import an external SDK directly in application or domain layers.

## Caching Strategy

- Cache embedding results keyed by content hash.
- Cache retrieval results keyed by query hash + top-k.
- Cache TTL: configurable per cache type.
- Use Redis adapter implementing a `CachePort` interface.

## Health & Readiness

- `GET /` returns basic health JSON.
- `GET /metrics` returns Prometheus-compatible metrics.
