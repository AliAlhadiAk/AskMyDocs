# AskMyDocs — Coding Standards

## TypeScript Rules

- Strict mode enabled. Always handle `null` / `undefined` explicitly.
- Use `interface` for contracts, `type` for unions/intersections.
- Prefer `readonly` properties on domain entities.
- No `any` — use `unknown` + type guards when dynamic typing is needed.
- Use barrel exports (`index.ts`) per module directory.

## NestJS Conventions

- Every module must have a `*.module.ts` with explicit `providers`, `controllers`, `imports`, `exports`.
- Use `@Injectable()` on all services and adapters.
- Use `@Inject(TOKEN)` for interface-based injection.
- Guard / interceptor / filter registration: global in `AppModule`, not per controller.
- Use DTOs with `class-validator` decorators for all controller inputs.

## File Naming

```
kebab-case.entity.ts       → domain entities
kebab-case.interface.ts    → interfaces
kebab-case.service.ts      → application services
kebab-case.adapter.ts      → infrastructure adapters
kebab-case.controller.ts   → presentation controllers
kebab-case.dto.ts          → DTOs
kebab-case.spec.ts         → unit tests
kebab-case.e2e-spec.ts     → e2e tests
```

## Error Handling

- Domain errors extend a base `DomainException` class (not `HttpException`).
- The global `HttpExceptionFilter` maps domain errors to HTTP status codes.
- Never throw raw `Error` — always use typed exceptions.

## Logging

- All log entries are structured JSON.
- Every log includes: `timestamp`, `level`, `message`, `context` (module name).
- Request logs include: `queryId`, `userId`, `method`, `path`, `latency`.
- Use NestJS `Logger` or the custom `StructuredLoggerService`.

## Testing

- Co-locate unit tests next to source files: `*.spec.ts`.
- E2E tests go in `test/` directory.
- Mock all external dependencies (LLM APIs, Qdrant, Elasticsearch, Redis).
- Name test suites matching the class under test.
- Each test file should be self-contained — no shared mutable state.
