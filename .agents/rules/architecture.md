# AskMyDocs — Architecture Rules

## Layered Architecture (strict dependency direction)

```
Presentation (Controllers / DTOs)
       ↓
Application (Services / Orchestrators)
       ↓
Domain (Entities / Value Objects / Interfaces)
       ↓
Infrastructure (Adapters / Repositories / External SDKs)
```

- **Domain layer** must NEVER import from `@nestjs/*`, `infrastructure/`, or any external SDK.
- **Application services** depend on domain interfaces, never on concrete infrastructure classes.
- **Infrastructure** implements domain interfaces and is injected via NestJS DI tokens.

## Module Conventions

| Concern | Directory | Example |
|---------|-----------|---------|
| Domain entities | `<module>/domain/entities/` | `document.entity.ts` |
| Domain interfaces | `<module>/domain/interfaces/` | `document-repository.interface.ts` |
| Application services | `<module>/application/` | `document.service.ts` |
| Infrastructure adapters | `<module>/infrastructure/` | `qdrant.adapter.ts` |
| Controllers & DTOs | `<module>/presentation/` | `document.controller.ts` |

## DI Token Naming

Use string tokens for adapter injection:
```ts
export const DOCUMENT_REPOSITORY = 'DOCUMENT_REPOSITORY';
export const EMBEDDING_PROVIDER = 'EMBEDDING_PROVIDER';
export const LLM_PROVIDER = 'LLM_PROVIDER';
export const VECTOR_REPOSITORY = 'VECTOR_REPOSITORY';
export const SEARCH_PROVIDER = 'SEARCH_PROVIDER';
```

## Design Patterns

- **Repository** — data access behind domain interfaces
- **Strategy** — interchangeable LLM / embedding providers
- **Factory** — `LlmProviderFactory` resolves provider from model string
- **Adapter** — wrap every external SDK (Qdrant, Elasticsearch, Redis, OpenAI, etc.)
- **Service Layer** — business logic in application services, not controllers

## SOLID Enforcement

- **S**: One class = one reason to change.
- **O**: New LLM providers are added as new adapter classes, no existing code modified.
- **L**: All provider adapters are substitutable via their interface.
- **I**: Small, focused interfaces (e.g. separate `EmbeddingProvider` from `LlmProvider`).
- **D**: Always depend on abstractions, never concrete implementations.
