# AskMyDocs — Security Rules

## Authentication

- All endpoints except `/` and `/metrics` require a valid JWT.
- JWT strategy uses `passport-jwt` with Bearer token extraction.
- Secrets loaded from env vars, never hardcoded.

## Authorization

- Use NestJS guards (`@UseGuards(JwtAuthGuard)`).
- Future: role-based access control via custom `@Roles()` decorator.

## Input Validation

- All DTOs use `class-validator` + `class-transformer`.
- Global `ValidationPipe` with `whitelist: true`, `forbidNonWhitelisted: true`.
- File uploads: validate MIME type against allowlist (`application/pdf`, `text/markdown`, `text/html`).

## Rate Limiting

- Use `@nestjs/throttler` for global rate limiting.
- Configurable via `RATE_LIMIT_TTL` and `RATE_LIMIT_MAX` env vars.
- Per-user limiting keyed by JWT `sub` claim.

## Prompt Injection Mitigation

1. Strip `<script>`, HTML tags, and control characters from user queries.
2. Enforce max query length.
3. Wrap user input in explicit delimiters in the prompt template.
4. Log flagged queries for audit.

## Secrets Management

- Never commit `.env` files.
- `.env.example` documents required vars with placeholder values.
- `.gitignore` must include `.env`.
