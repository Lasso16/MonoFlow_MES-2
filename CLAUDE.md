# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Stack

- Backend: .NET 10 (C#), Clean Architecture, MediatR 14, EF Core 10 + Npgsql, xUnit + Moq for tests
- Frontend: React 19 + Vite 8 + TypeScript 6 + MUI 9 + TanStack Query 5 + React Router 7 + React Hook Form + Zod, Vitest + Testing Library
- DB: PostgreSQL 16 (snake_case via `EFCore.NamingConventions`)
- Orchestration: Docker Compose (`postgres`, `api`, `seeds`, `frontend`)
- Solution file: `backend/MonoFlow.slnx` (new XML solution format, not `.sln`)

## Common commands

Docker (full stack, primary workflow):
```bash
docker-compose --env-file .env.docker up -d --build   # first run / rebuild
docker-compose up -d                                  # subsequent runs
docker-compose down                                   # stop (keep DB volume)
docker-compose down -v                                # stop + wipe postgres_data
docker exec -it monoflow-postgres psql -U postgres -d monoflow_dev
```

Backend (from `backend/`):
```bash
dotnet restore
dotnet build MonoFlow.slnx
dotnet run --project MonoFlow.api                                          # http://localhost:5266 locally, :5000 in Docker
dotnet test                                                                # all test projects
dotnet test MonoFlow.application.tests                                     # single project
dotnet test --filter "FullyQualifiedName~CreateOrdenHandlerTests"          # single class
dotnet test --filter "FullyQualifiedName~CreateOrdenHandlerTests.Handle_Succeeds"  # single test
dotnet ef migrations add <Name> --project MonoFlow.infrastructure --startup-project MonoFlow.api
dotnet ef database update      --project MonoFlow.infrastructure --startup-project MonoFlow.api
```

Frontend (from `frontend/`):
```bash
npm install
npm start                # vite dev server, proxies /api -> http://localhost:5266
npm run build            # tsc -b --force && vite build
npm run lint
npm test                 # vitest
npm test -- <pattern>    # single file/test
npm run test:ui          # vitest UI
```

## Architecture

Clean Architecture, four backend projects with a strict dependency direction `api -> application -> domain` and `infrastructure -> application/domain`:

- `MonoFlow.domain` — aggregates under `Aggregates/<Name>/` (Articulos, Eventos, Incidencias, Operaciones, Operarios, Ordenes, Producciones, Rechazos, RegistrosTrabajo, SesionesOperarios, TiposEvento/Incidencia/Operacion/Rechazo). `Result/` defines a domain `Result<T>` with `FailureStatus` (NotFound/etc.) used by query handlers. No external deps.
- `MonoFlow.application` — CQRS via MediatR. Each aggregate folder holds `Commands/`, `Queries/`, `Handlers/`, `Validators/`, `DTOs/`. `Common/IAppDbContext.cs` exposes both tracked `DbSet<T>` (writes) and `IQueryable<T>` `*Read` projections (reads). `Common/CommandResult` is the command return type; query handlers return domain `Result<T>`. Validators implement custom `ICommandValidator<TRequest>` (not FluentValidation) and are auto-registered by `AddCommandValidators` scanning the application assembly.
- `MonoFlow.infrastructure` — `Persistance/AppDbContext.cs` (note misspelling), per-aggregate `Repositories/`, `EntityConfigurations/` (EF Core fluent configs), `Outbox/OutboxMessage*`, EF migrations in `Migrations/`. Repositories are registered scoped in `Program.cs`.
- `MonoFlow.api` — REST controllers in `Controllers/` (`Articulo`, `Maestros`, `Operacion`, `OperacionRegistro`, `Operario`, `Orden`). `Infrastructure/GlobalExceptionHandler.cs` returns RFC7807 `ProblemDetails` for unhandled exceptions. `BackgroundServices/ProcessOutboxMessagesJob.cs` drains the outbox. EF migrations run automatically on startup via `context.Database.MigrateAsync()`.

Controllers dispatch to MediatR and map `CommandResult`/`Result<T>` to HTTP: success -> Ok/NoContent, `FailureStatus.NotFound` or `Message.Contains("no existe"/"No se encontró")` -> 404, `Contains("Ya existe")` -> 409, else 400. There is no auth middleware wired (`UseAuthorization` is called but no AuthN scheme is registered), and `UseHttpsRedirection` is intentionally disabled — treat any added endpoint as anonymous unless you explicitly add auth.

CORS reads `Cors:AllowedOrigins` from config; in Docker it's `CORS_ORIGIN_0` env. Connection string comes from `ConnectionStrings:DefaultConnection`; startup throws if missing.

Frontend layout:
- `src/Router.tsx` — `createBrowserRouter` with lazy routes. `/` redirects to `/terminal`. `/admin/*` is wrapped by `ProtectedRoute` (`components/auth`), `/terminal/*` uses `TerminalLayout`.
- `src/api/apiClient.ts` — single fetch wrapper. Understands two backend response shapes: raw JSON, and the `{ isSuccess, value, error }` wrapper from `CommandResult`. Normalizes errors via `normalizeProblemDetails`. `getAllPagedAggregateList` fetches page 1 then parallel-fetches remaining pages (size 1000) — be careful with this on large datasets.
- `src/api/*Api.ts` — one file per aggregate, returns `Result<T>` from `src/model/Result.ts`.
- `src/hooks/queries/` — TanStack Query hooks layered over the `*Api` modules. `main.tsx` configures `staleTime: 5min`, `retry: 1`, `refetchOnWindowFocus: false`.
- `src/pages/` — `admin/` (dashboard, ordenes, crear-orden, estado-planta, informes, login), `terminal/`, `layouts/`.
- Vite dev proxy: `/api/*` -> `http://localhost:5266` with prefix stripped. The API URL in production builds comes from `VITE_API_URL` build arg.

## Outbox + domain events

Aggregates raise domain events; persistence writes them to `outbox_messages` (configured in `Outbox/OutboxMessageConfiguration.cs`). `ProcessOutboxMessagesJob` (hosted service in API) polls and dispatches. Don't add side-effects directly in handlers — emit a domain event and let the outbox handle it.

## Database

- Snake_case is enforced via `EFCore.NamingConventions` (set in `AppDbContext`). When adding entities, configure them in `EntityConfigurations/` and register via `OnModelCreating`.
- EF migrations live in `MonoFlow.infrastructure/Migrations/`. The API auto-migrates at startup; you only need to add migrations, not apply them manually in Docker.
- `backend/seed_data.sql` is loaded by a separate `seeds` docker service after the API is healthy. It is idempotent (`ON CONFLICT DO NOTHING`): 100 operarios, 2 tipos_operacion, 8 ordenes + articulos/operaciones.

## Tests

Backend test projects: `MonoFlow.application.tests` (handlers/validators, organized per aggregate, uses Moq) and `MonoFlow.domain.tests` (aggregate behavior). xUnit. Both reference application + domain only.

Frontend: Vitest + `@testing-library/react` + `jsdom`, setup in `src/setupTests.ts`. Test files colocated next to source (`*.test.ts(x)`).

## Conventions

- File/folder naming is Spanish (Ordenes, Articulos, Operarios). Keep new aggregate folders in Spanish to match.
- Per-aggregate folder layout in `application/`: `Commands/`, `Queries/`, `Handlers/`, `Validators/`, `DTOs/`. Mirror it for new aggregates.
- Command handlers return `CommandResult` / `CommandResult<T>`; query handlers return domain `Result<T>`. Don't throw for expected business failures — return a failure result.
- JSON serializer: `ReferenceHandler.IgnoreCycles`, ignore-nulls when writing, `JsonStringEnumConverter` for enums. New enums serialize as strings by default.
- `AppDbContext` namespace is `MonoFlow.infrastructure.Persistance` (misspelled "Persistance"). Match it when adding files there.
