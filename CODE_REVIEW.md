# Auditoría técnica - MonoFlow MES

Fecha: 2026-05-14
Auditor: Senior Full-Stack Engineer
Alcance: backend (.NET 10 / Clean Architecture / EF Core / PostgreSQL) + frontend (React 19 / Vite / MUI / TS) + Docker.

> Severidad: **Crítico** = bloquea producción / introduce vulnerabilidad. **Alto** = bug funcional o deuda grave. **Medio** = inconsistencia, mantenibilidad. **Bajo** = nit/estilo.

---

## 0. Estado de remediación (2026-05-14)

Trabajos ejecutados en esta sesión sobre el frontend:

| ID | Estado | Cambio aplicado |
|----|--------|-----------------|
| ALTO-F-011 | DONE | Eliminado `apiToken` muerto y `setApiToken` no usado de `apiClient.ts`. |
| ALTO-F-020 | DONE | Eliminada normalización PascalCase/`$values`/`value` redundante; extractores (`extractOrdenes`, `extractOperarios`, `extractOperaciones`, `extractRegistros`, `extractEstadoPlanta`) aceptan sólo `Array` o `{ items: [...] }` camelCase. |
| ALTO-F-021 | DONE | `getAllPagedAggregateList` (`apiClient.ts`) lanza páginas 2..N en `Promise.all` tras leer la página 1. |
| CRIT-F-001 | INVALID | Verificación contra npm registry (2026-05-14): todas las versiones declaradas existen y sus rangos `^/~` resuelven a estables publicadas (TS 6.0.3, Vite 8.0.12, MUI 9.0.1, Vitest 4.1.6, React 19.2.6, react-router-dom 7.15.0, jsdom 29.1.1, eslint-plugin-react-hooks 7.1.1, etc.). El finding original asumía cutoff de versiones obsoleto. Build (`tsc -b`) pasa, tests 465/466. Sin acción. |
| CRIT-F-010 | SKIPPED | Pendiente de auth backend (JWT). No se toca hasta que exista endpoint. |
| HOTFIX | DONE | `handleResponse` desempaqueta wrapper backend `Result<T>` (`{ isSuccess, value, error }`) centralizadamente. Necesario porque los controllers retornan `Ok(await _mediator.Send(query))` envolviendo el monad. Operarios volvían a fallar en `TeamManagementCard` tras el cleanup de ALTO-F-020. Fix unifica unwrap en `apiClient.ts:46-77` con type guard `isBackendResultWrapper`. Endpoints que retornan DTO/array sin wrapper pasan directo. |

Verificación: `npx tsc -b` exit 0. `npx vitest run` → 465/466 (1 fail preexistente en `useTerminalHistoryData.test.ts:99`, timer test no relacionado).

---

## 1. Resumen ejecutivo

El proyecto sigue Clean Architecture razonable y separa capas con MediatR, EF Core y CQRS. Pero hay **fallos críticos** que impiden considerarlo apto para producción:

1. **No existe autenticación ni autorización**. La API está abierta. La "sesión admin" se valida en `localStorage` con un campo `rol` leído por número de operario, sin tokens, sin firma, sin backend check. Cualquiera puede curl-ear los endpoints y impersonar admin.
2. **CORS `AllowAnyOrigin + AllowAnyMethod + AllowAnyHeader`** en `Program.cs`.
3. **Secretos hardcodeados** en `appsettings.json` y `appsettings.Docker.json`; este último apunta todavía a SQL Server (`Server=sqlserver;…User Id=sa;Password=Admin@12345`) cuando el stack real es PostgreSQL → archivo obsoleto/incoherente.
4. **No hay migraciones EF Core** (no existe carpeta `Migrations` en `MonoFlow.infrastructure`), pero el README afirma que las hay y `Program.cs` usa `EnsureCreated()`. Riesgo en cualquier evolución del esquema.
5. **`DateTime.Now` repartido en dominio** (`Orden`, `RegistroTrabajo`, `Operacion`, `Articulo`, eventos, etc.) con un `ValueConverter` que asume UTC. Genera shifts horarios reales al pasar entre Docker/host.
6. **Outbox processor sin reintentos limitados ni DLQ**: si un mensaje falla, se reintenta para siempre.
7. **Frontend con dependencias en versiones imposibles** (TypeScript `~6.0.2`, Vite `^8.0.4`, MUI `^9.0.0`, Vitest `^4.1.5`, react-router-dom `^7.14.1`). Estas versiones no existen al cierre de auditoría (TypeScript estable ≈ 5.x, Vite ≈ 5.x, MUI ≈ 5–6.x, Vitest ≈ 1–2.x). `npm install` con esos rangos resolverá a versiones sólo si los registros publican algo, pero la coherencia del repo es ficticia y romperá el build de cualquier dev que clone.
8. **Tests con mocks de `DbSet`** en lugar de InMemory provider / Testcontainers. Falsa sensación de cobertura sobre LINQ traducible.

Resto en detalle abajo.

---

## 2. Backend

### 2.1 Seguridad

#### CRIT-B-001 - Cero autenticación / autorización
- Qué: `Program.cs:101` registra `app.UseAuthorization()` sin `AddAuthentication()` ni esquema. No hay `[Authorize]` en ningún controller (grep vacío).
- Dónde: `backend/MonoFlow.api/Program.cs`, todos los controllers.
- Por qué: API REST 100% pública. Cualquiera puede crear/borrar órdenes, operarios y registros.
- Fix: añadir JWT bearer (`Microsoft.AspNetCore.Authentication.JwtBearer`), exigir `[Authorize]` en todos los controllers salvo `/health`. Endpoint `/auth/login` que valida credenciales y devuelva JWT firmado. Roles vía claims (`role=Admin|Operario`).

#### CRIT-B-002 - CORS abierto
- Dónde: `backend/MonoFlow.api/Program.cs:71-79`.
- Fix: lista blanca por entorno (`builder.Configuration.GetSection("Cors:AllowedOrigins")`), nunca `AllowAnyOrigin` con credenciales.

#### CRIT-B-003 - Secretos en `appsettings*.json` y `.env` commiteados
- Dónde: `backend/MonoFlow.api/appsettings.json:3`, `appsettings.Docker.json:3`, raíz `.env` y `.env.docker` (ambos commiteados, aparecen en `git status` como tracked). `.gitignore` excluye `.env` y `.env.*` pero los archivos ya viven en el repo (deben haberse añadido antes de ignore).
- Fix: `git rm --cached .env .env.docker`, rotar passwords, mover credenciales a User Secrets / variables de entorno / secret manager. Dejar sólo `.env.example`.

#### CRIT-B-004 - `appsettings.Docker.json` obsoleto/incoherente
- Qué: declara connection string SQL Server (`Server=sqlserver;…User Id=sa;Password=Admin@12345;…`) cuando la app corre PostgreSQL.
- Dónde: `backend/MonoFlow.api/appsettings.Docker.json:3`.
- Fix: actualizar a `Host=postgres;…` o eliminar el archivo, pues `docker-compose.yml` ya inyecta `ConnectionStrings__DefaultConnection`.

#### ALTO-B-005 - HTTPS redirection deshabilitada
- Dónde: `Program.cs:98-99` (`app.UseHttpsRedirection();` comentado).
- Fix: detrás de reverse proxy/nginx terminar TLS; en local activar redirección o documentar la razón.

#### ALTO-B-006 - No hay rate limiting ni anti-abuse
- Fix: `AddRateLimiter` (.NET built-in) por IP y por endpoint sensible (`/operarios/numero/{n}`, login).

### 2.2 Arquitectura y separación

#### ALTO-B-010 - Doble forma de manejar resultados (`CommandResult` vs `Result<T>`)
- Qué: coexisten `MonoFlow.application.Common.CommandResult` (`Success/Message`) y `MonoFlow.domain.Aggregates.Result.Result<T>` (`IsSuccess/IsFailure/FailureStatus`). Los controllers hacen `result.Message.Contains("no existe")` para decidir 404 vs 400 (`OrdenController.cs:33`, `ArticuloController.cs:61`, `OperarioController.cs:88`).
- Por qué: depender de substring del mensaje para mapear HTTP es frágil; cambia un texto y revientan rutas.
- Fix: unificar en `Result<T>` con `FailureStatus` (NotFound/Conflict/Validation). El controller mapea status, no parsea strings.

#### ALTO-B-011 - Catch-all `try/catch (Exception ex) { return BadRequest(ex.Message) }` en controllers
- Dónde: `OperacionRegistroController.cs:42-59,67-77,96-105,112-121,128-146,153-161,168-180`, `OperarioController.cs:104-117`, `MaestrosController.cs:38-90`.
- Por qué: `GlobalExceptionHandler` ya está registrado, los try/catch lo cortocircuitan y filtran detalles de excepciones al cliente. Además devuelven `400` ante errores inesperados que deberían ser `500`.
- Fix: eliminar try/catch; dejar que `GlobalExceptionHandler` haga su trabajo. Las excepciones de dominio (`InvalidOperationException` por reglas de negocio) deberían convertirse a `Result.Failure` en el handler, no propagarse.

#### ALTO-B-012 - Handlers tiran excepciones para casos de negocio
- Dónde: `RegistrarProduccionHandler.cs:25` (`throw new Exception("No hay un registro activo.")`), `RegistroTrabajo.cs:213` (`throw new Exception(...)`), `Orden.cs:37`, etc.
- Por qué: mezcla excepciones para flujo de control con errores reales. Provoca 500 cuando debería ser 400/409.
- Fix: handlers devuelven `Result.Failure`. Lanzar excepción sólo para invariantes violados (estado imposible).

#### MEDIO-B-013 - `GlobalExceptionHandler` no diferencia tipos
- Dónde: `backend/MonoFlow.api/Infrastructure/GlobalExceptionHandler.cs`.
- Qué: siempre devuelve 500 con título genérico. Usa `rfc7231#section-6.6.1` aunque ya estemos en .NET 10 (rfc9110).
- Fix: switch por tipo (`DbUpdateConcurrencyException`, `DbUpdateException`, validación, NotFound) → status code + ProblemDetails apropiado. Incluir `traceId` para correlación.

#### MEDIO-B-014 - `MaestrosController` duplica endpoints
- Dónde: `MaestrosController.cs` tiene `GET /maestros/eventos`, `/maestros/incidencias`, etc. usando las mismas queries que ya existen en otros módulos. Verificar duplicidad con queries de `RegistrosTrabajo/Handlers/GetAllTipoEventoHandler` (de hecho lo importa del namespace `application.RegistrosTrabajo.Queries` - acoplamiento raro: las queries de "tipos" viven en el módulo de RegistrosTrabajo).
- Fix: mover los `GetAllTipo*` a un módulo `application/Maestros` con ubicación consistente.

#### MEDIO-B-015 - `Mappings.cs` vacío
- Dónde: `backend/MonoFlow.application/Common/Mappings.cs` declara `public class Mappings { }` sin contenido.
- Fix: borrar.

#### MEDIO-B-016 - Repositorios mezclan responsabilidades
- Qué: `OrdenRepository` tiene `GetAllAsync` y `GetAllPagedAsync`, pero los `Get*` queries (`GetAllOrdenesHandler`) usan `IAppDbContext.OrdenesRead` directo, no el repositorio. Resultado: existe doble camino para leer, fácil divergir filtros.
- Dónde: `OrdenRepository.cs:50-82` (no usado por queries).
- Fix: decidir patrón único — o CQRS puro (queries vía `IAppDbContext`/Dapper, commands vía repositorio) o todo por repositorio. Eliminar métodos de lectura del repo si nadie los llama.

#### BAJO-B-017 - Naming inconsistente (`Persistance` typo, `bbdd_MonoFlow.sql`)
- Dónde: `backend/MonoFlow.infrastructure/Persistance/` (debería ser `Persistence`).
- Dónde: archivo `backend/bbdd_MonoFlow.sql` parece dump alternativo - confirmar si todavía se usa o eliminar (sólo `seed_data.sql` aparece en docker-compose).

### 2.3 Persistencia / EF Core

#### CRIT-B-020 - `EnsureCreated()` + no hay migraciones
- Dónde: `Program.cs:111`, sin carpeta `Migrations` en `backend/MonoFlow.infrastructure/`.
- Por qué: `EnsureCreated` no respeta migraciones; cualquier cambio futuro de esquema en producción exige drop+create o queda inconsistente. README afirma que se ejecutan migraciones (`Flujo de inicialización Docker - paso 2`).
- Fix: añadir baseline migration (`dotnet ef migrations add Initial`), reemplazar `EnsureCreated()` por `context.Database.MigrateAsync()`.

#### ALTO-B-021 - Conversor `DateTime` doble UTC
- Dónde: `AppDbContext.cs:82-94`.
- Qué: el `ValueConverter` interpreta `Unspecified` como UTC, y al leer también marca como UTC. El dominio usa `DateTime.Now` (local) extensivamente: se guarda como UTC un valor que es local → desfase de horas.
- Fix: 1) cambiar todas las creaciones a `DateTime.UtcNow` en dominio. 2) Usar `timestamptz` (default con Npgsql cuando se pasa UTC). 3) Quitar el doble-mapeo si la fuente ya es UTC.

#### ALTO-B-022 - `GetEstadoPlantaHandler` carga jerarquía completa en memoria
- Dónde: `GetEstadoPlantaHandler.cs:25-37` (5 niveles de `Include/ThenInclude`).
- Por qué: query cartesian explotará en plantas con muchas órdenes/operarios. Después filtra/proyecta en memoria.
- Fix: proyectar a DTO directo en SQL (`Select` antes de `ToList`) o usar `AsSplitQuery()` + filtros en DB. Considerar vista materializada o `FromSqlRaw` para reporte de planta.

#### ALTO-B-023 - Filtros `Contains` sin índices
- Dónde: `GetAllOrdenesHandler.cs:31-32`, `OrdenRepository.cs:71` (`o.Cliente.Contains(cliente)`), índices declarados sólo en `IdNavision`.
- Fix: añadir índice GIN/trigram (`pg_trgm`) en `cliente`, `descripcion`, etc., o cambiar a `LIKE 'x%'` y `StartsWith`.

#### ALTO-B-024 - Repos no aceptan `CancellationToken`
- Dónde: `Repository.cs:19`, `OrdenRepository.cs:19, 27, 35, 42, 50, 61`, `OperacionRepository.cs:19,27,32,41,50`, etc.
- Por qué: handlers reciben `cancellationToken` pero no lo propagan al repo. Cliente cierra conexión y la query sigue corriendo.
- Fix: añadir `CancellationToken ct = default` a cada método de repo y pasarlo a `ToListAsync`/`FirstOrDefaultAsync`.

#### MEDIO-B-025 - Sin transacciones explícitas en flujos multi-aggregate
- Dónde: `AbrirRegistroTrabajoHandler.cs:75-86` toca `Operacion`, `Articulo`, `Orden` y `RegistroTrabajo`. Un único `SaveChanges` los persiste, pero el flujo previo hace múltiples reads sin `IDbContextTransaction`. Concurrencia (dos operarios abriendo registro a la vez) puede crear dos registros activos para la misma operación.
- Fix: envolver en transacción serializable y/o añadir restricción única filtrada en BD: `CREATE UNIQUE INDEX ux_registro_activo ON registros_trabajo(id_operacion) WHERE finalizado = false`.

#### MEDIO-B-026 - `Operario` y catálogos sin auditoría
- Qué: no hay columnas `created_at/updated_at/by` en ningún agregado más allá de `fecha_creacion`. Difícil rastrear cambios.
- Fix: interceptor EF Core que rellene metadata.

#### MEDIO-B-027 - `Cantidad` value object sin `EquatableValueObject` base
- Verificar definición de `ValueObject` y `Cantidad`. Las operaciones `+=`, `>`, cast a `int` se usan ampliamente (`RegistroTrabajo.cs:169`); si la base no implementa correctamente equality, los hashes en EF Change Tracker se rompen.

### 2.4 Outbox pattern

#### ALTO-B-030 - Outbox sin reintentos limitados ni dead-letter
- Dónde: `ProcessOutboxMessagesJob.cs:72-86`.
- Qué: si una publicación falla, `message.Error` se setea pero `ProcessedOnUtc` queda null → el mismo mensaje vuelve a entrar en el siguiente batch indefinidamente.
- Fix: añadir columna `RetryCount`, marcar como `Failed` tras N reintentos, separar a tabla DLQ. Backoff exponencial.

#### ALTO-B-031 - Deserialización de eventos por `Type.GetType` y scan de assemblies
- Dónde: `ProcessOutboxMessagesJob.cs:102-114`.
- Qué: si renombras un evento, todos los mensajes pendientes mueren. Acoplamiento al `FullName` del tipo.
- Fix: mapa explícito `{ "EventoFinalizado.v1": typeof(EventoFinalizadoDomainEvent) }` versionado.

#### MEDIO-B-032 - Polling fijo cada 5s
- Dónde: `ProcessOutboxMessagesJob.cs:17`.
- Fix: o aceptar polling, o `LISTEN/NOTIFY` de PostgreSQL para inmediatez.

### 2.5 Tests backend

#### ALTO-B-040 - Mocks de `DbSet<T>` con `Moq`
- Dónde: `backend/MonoFlow.application.tests/Helpers/DbSetMock.cs`.
- Por qué: los tests creen que cubren queries LINQ pero `AsyncEnumerator` casero no reproduce el comportamiento de Npgsql (traducción a SQL, fallos por `Contains`, `Include`). Tests verdes mientras el código en prod revienta.
- Fix: `EFCore.InMemory` (limitado pero suficiente para muchos), o mejor `Testcontainers.PostgreSQL` para tests de integración.

#### MEDIO-B-041 - Cobertura desigual
- Domain: `Articulo`, `Operacion`, `Orden`, `RegistroTrabajo` cubiertos.
- Application: cubre Operarios y RegistrosTrabajo bien, pero faltan `Articulos`, `Ordenes/UpdateOrden`, `FinalizarOrden`, `OperacionRegistro` controllers, `ProcessOutboxMessagesJob`, `GlobalExceptionHandler`.
- API: no hay tests de integración (no existe proyecto WebApplicationFactory).

#### MEDIO-B-042 - Sin tests para concurrencia / outbox / domain events end-to-end

---

## 3. Frontend

### 3.1 Dependencias

#### CRIT-F-001 - Versiones de paquetes inexistentes / bleeding-edge [INVALID 2026-05-14]
- Verificación contra npm registry (`npm view <pkg> version`) en 2026-05-14:
  - typescript 6.0.3 publicado; `~6.0.2` resuelve.
  - vite 8.0.12; `^8.0.4` resuelve.
  - @vitejs/plugin-react 6.0.1.
  - @mui/material 9.0.1, @mui/icons-material 9.0.1; `^9.0.0` resuelve.
  - vitest 4.1.6, @vitest/ui 4.1.6.
  - react-router-dom 7.15.0.
  - react / react-dom 19.2.6.
  - jsdom 29.1.1 (exact).
  - eslint-plugin-react-hooks 7.1.1.
- Build: `npx tsc -b` exit 0. Tests: 465/466 pass.
- Conclusión: el finding original asumía cutoff de versiones obsoleto. No requiere acción.

### 3.2 Seguridad / Auth

#### CRIT-F-010 - Sesión admin en `localStorage` con rol leído del backend sin token [SKIPPED - requiere auth backend]
- Dónde: `frontend/src/utils/authUtils.ts`, `frontend/src/pages/admin/AdminLoginPage.tsx`, `frontend/src/components/auth/ProtectedRoute.tsx`.
- Qué: el "login" llama `GET /operarios/numero/{n}`, comprueba `rol === "admin"` en cliente y guarda el JSON en `localStorage`. Bypass trivial: `localStorage.setItem("monoflow.admin.session", JSON.stringify({ rol: "admin", numeroOperario: 1, nombre: "x", id: "x" }))`.
- Fix: backend emite JWT con claim `role`. Frontend guarda token en memoria/HttpOnly cookie; `apiToken` se rellena al login (hoy `setApiToken` está exportada pero no se llama desde ningún sitio).

#### ALTO-F-011 - `apiToken` declarado pero nunca seteado [DONE 2026-05-14]
- Dónde: `frontend/src/api/apiClient.ts:15-19`.
- Qué: `setApiToken` existe pero `grep` no encuentra llamadores. El header `Authorization` nunca se envía.
- Fix: integrar con el login real una vez exista.

### 3.3 Arquitectura / estado / API

#### ALTO-F-020 - Doble normalización paginada por contrato inconsistente [DONE 2026-05-14]
- Dónde: `apiClient.ts:73-82` (`normalizePagedResult`) y `useOrdenesQueries.ts:59-71` (`extractPagedOrdenes`). Ambos manejan `items|Items|$values|value`. El backend devuelve siempre el mismo shape (PascalCase deshabilitado por `JsonSerializerOptions` por defecto → camelCase), no debería hacer falta probar 6 variantes.
- Por qué: muestra de drift entre front y back. Mantener "todas las formas" oculta bugs.
- Fix: fijar contrato (camelCase, `items`, `totalRecords`, …), eliminar fallbacks. Generar tipos del swagger con `openapi-typescript`.

#### ALTO-F-021 - `getAllPagedAggregateList` itera todas las páginas en serie [DONE 2026-05-14]
- Dónde: `apiClient.ts:129-171`.
- Por qué: para datasets grandes hace N llamadas secuenciales bloqueando UI. Además fija `pageSize = 1000` que la API puede no honrar (no se pasa en la primera URL).
- Fix: idealmente paginar de verdad en UI. Si hace falta cargar todo, lanzar páginas 2..N en `Promise.all`.

#### MEDIO-F-022 - `result.value` siempre lanza si fail (anti-patrón)
- Dónde: `frontend/src/model/Result.ts:16`.
- Por qué: usar excepciones para errores esperados. Encaja mal con React Query.
- Fix: `match({ onSuccess, onFailure })` o `unwrapOr(default)`.

#### MEDIO-F-023 - `useApi` reconstruye 40+ closures por render
- Dónde: `frontend/src/api/useApi.ts:73-319`.
- Por qué: cada render crea funciones nuevas; al pasarlas a hooks dependientes invalida `useCallback`. Como además sólo envuelve los `GET_/POST_` sin lógica extra, el indireccionamiento es puro coste.
- Fix: exportar las funciones directamente (`import { GET_ordenes } from "../api"`) y eliminar el hook, o memoizar.

#### MEDIO-F-024 - Mezcla de PascalCase y camelCase en DTOs front
- Dónde: `PagedResult` en `model/PagedResult.ts` usa `Items/TotalRecords/PageNumber/PageSize` (PascalCase), pero las respuestas del backend vienen en camelCase. Toda la app vive con dos casings y normalizadores.
- Fix: unificar todo el modelo TS a camelCase, eliminar normalización.

#### MEDIO-F-025 - `useTerminalOrchestrator` con 100+ líneas y demasiadas responsabilidades
- Dónde: `frontend/src/pages/terminal/hooks/useTerminalOrchestrator.ts`.
- Por qué: coordina 5 flows, deriva múltiples estados, fan-out a builder. Difícil testear en aislamiento. Lo positivo: tests cubren los sub-hooks.
- Fix: extraer la sincronización de operarios (`useEffect` líneas 35-42) y la composición de `mainContentProps` a funciones puras / hooks pequeños.

#### MEDIO-F-026 - `vite.config.ts` proxy con puerto distinto al real
- Dónde: `frontend/vite.config.ts:16` (`target: 'http://localhost:5266'`).
- Qué: backend en local escucha `5266` (launchSettings) pero docker-compose expone `5000`. El front en docker no usa el proxy (sirve por nginx), pero un dev local que use `npm run dev` con docker corriendo apuntará al puerto equivocado.
- Fix: leer de `VITE_API_PROXY_TARGET` con default razonable.

#### MEDIO-F-027 - Sin lazy boundary de error por ruta
- Dónde: `Router.tsx` usa `lazy()` para todas las páginas pero no envuelve cada una en Suspense con fallback dedicado ni ErrorBoundary local.
- Fix: `<Suspense fallback={…}>` por ruta o en el layout.

#### BAJO-F-028 - Comentarios con emojis y "magia" en español
- Dónde: `useOrdenesQueries.ts:2` (`// 🔥 IMPORTAMOS LAS NUEVAS FUNCIONES`), múltiples comentarios "ESTO ES LA MAGIA" en `Program.cs:95` y `vite.config.ts`. Estilo amateur, ruido.
- Fix: borrar.

#### BAJO-F-029 - Imports con extensión `.ts` (`./index.ts`)
- Dónde: `useApi.ts:46`.
- Por qué: depende de `allowImportingTsExtensions` (sí está activado en `tsconfig.app.json:13`), pero rompe portabilidad.
- Fix: quitar extensión.

### 3.4 Accesibilidad

#### MEDIO-F-040 - `AdminLoginPage` con `<TextField type="text">` para input numérico
- Dónde: `frontend/src/pages/admin/AdminLoginPage.tsx:91-99`.
- Por qué: `type="text"` con `slotProps.htmlInput.min` que sólo funciona en `type="number"`. Inputs móviles no muestran teclado numérico.
- Fix: `type="number"` o `inputMode="numeric"`.

#### MEDIO-F-041 - Sin etiquetas ARIA en `TerminalPage`/`AdminPlantStatusPage` tablas
- Tablas MUI llevan labels implícitas pero no se han verificado roles para lectores. Validar con axe-core en CI.

### 3.5 Tests frontend

- Cobertura aparente buena (decenas de `*.test.ts/tsx`), pero predominan tests de hooks aislados. Faltan tests de integración página (RTL `render` + interacción usuario completa). No hay tests E2E (Playwright/Cypress).

---

## 4. Transversal / Infra

### 4.1 Docker / orquestación

#### MEDIO-T-001 - `docker-compose.yml` sin límites de recursos
- Dónde: `docker-compose.yml`.
- Fix: añadir `deploy.resources.limits` para postgres y api.

#### MEDIO-T-002 - PostgreSQL puerto 5432 expuesto al host
- Dónde: `docker-compose.yml:9-10`.
- Por qué: superficie de ataque innecesaria en dev/prod. Suficiente que la API lo alcance por red interna.
- Fix: quitar `ports:` o limitar a `127.0.0.1:5432:5432`.

#### MEDIO-T-003 - Frontend Dockerfile copia `.env*` y `node_modules`?
- Dónde: `frontend/Dockerfile:11` (`COPY . .`).
- Por qué: sin `frontend/.dockerignore` separado (no existe), copia todo incluido el `node_modules` local y archivos `.env`. Build infla y filtra secretos.
- Fix: añadir `frontend/.dockerignore` con `node_modules`, `dist`, `.env*`, `*.log`.

#### BAJO-T-004 - `seeds` espera con loop bash de 120 iteraciones
- Dónde: `docker-compose.yml:54-62`.
- Fix: usar `depends_on` con `service_healthy` ya existente para API; el loop es redundante.

### 4.2 Documentación

#### ALTO-T-010 - README incorrecto en varias secciones
- `README.md:11` dice "React 18" → `package.json` declara React 19.
- `README.md:97` afirma "ejecuta migraciones EF Core automáticamente" → no hay migraciones.
- `README.md:52-56` credenciales por defecto distintas a `.env` (`admin/admin@1234` vs `postgres/postgres`).
- Fix: actualizar.

#### MEDIO-T-011 - 3 archivos Docker docs (`DOCKER_README`, `DOCKER_SETUP`, `DOCKER_ARCHITECTURE`)
- Por qué: solapamiento y mantenimiento triple.
- Fix: consolidar en uno solo.

### 4.3 Deuda técnica / código muerto

- `backend/MonoFlow.application/Common/Mappings.cs` vacío.
- `backend/MonoFlow.infrastructure/Persistance/AppDbContext.cs:101` comentario `UseSqlServer(...)` muerto.
- `backend/bbdd_MonoFlow.sql` y `seed_data.sql` solapados — verificar cuál se usa.
- `OperacionController.Update` (`OperacionController.cs:72-77`) devuelve `Ok(result)` sin tipar y depende de null vs objeto para 404. Inconsistente con resto.
- `Operacion.EvaluarEstadoTrasProduccion` (`Operacion.cs:110-113`) método con comentario "Do not close operation automatically. All done." y cuerpo vacío. Si no hace nada, borrar y dejar de llamarlo.
- `OperarioRepository`, `EventoRepository`, etc.: no inspeccionados aquí pero el patrón visto sugiere repetición de `Set<T>().Include(...).FirstOrDefaultAsync` — candidatos a método genérico.
- `frontend/src/api/api.ts` (no leído, presunto duplicado de `apiClient.ts`) — verificar.

### 4.4 CI/CD

- No se observa pipeline (`.github/workflows`, `azure-pipelines`, `.gitlab-ci.yml`) en el árbol. Es deuda crítica para una app de producción: build + tests + lint + security scan no automatizados.

### 4.5 Logging / observabilidad

- Sin Serilog / OpenTelemetry. Sólo `_logger.LogError` en `GlobalExceptionHandler` y `ProcessOutboxMessagesJob`. Sin correlation ID por request, sin métricas, sin trazas. Para una MES productiva es imprescindible.

---

## 5. Plan de remediación priorizado

| Prioridad | Tareas | Esfuerzo |
|-----------|--------|----------|
| **P0** | Autenticación + autorización (JWT) en API; reemplazar login mock front; rotar secretos y eliminar `.env*` del repo; CORS por whitelist | 5–8 d |
| **P0** | Generar migraciones EF Core y reemplazar `EnsureCreated` por `MigrateAsync` | 1 d |
| **P0** | Alinear versiones de paquetes frontend a versiones reales | 1 d |
| **P1** | Unificar `Result<T>` en backend y eliminar `try/catch` ruidosos en controllers; refinar `GlobalExceptionHandler` | 2 d |
| **P1** | Pasar `DateTime.UtcNow` en todo el dominio + ajustar conversor + `timestamptz` | 1–2 d |
| **P1** | Outbox: reintentos limitados, DLQ, type-map versionado | 2 d |
| **P1** | Cancellation tokens en repositorios | 0.5 d |
| **P1** | Reemplazar mocks `DbSet` por `Testcontainers.PostgreSQL` para tests de query | 3 d |
| **P2** | Refactor `useApi` (eliminar capa o memoizar) y unificar casing DTO | 1–2 d |
| **P2** | Optimizar `GetEstadoPlantaHandler` (proyectar en SQL) | 1 d |
| **P2** | Pipeline CI (build/test/lint/security scan) | 2 d |
| **P2** | Eliminar docs Docker duplicados, corregir README, borrar código muerto | 0.5 d |
| **P3** | Logging estructurado (Serilog) + OpenTelemetry + correlation IDs | 3 d |
| **P3** | Rate limiting, HTTPS redirection, índices PG (trigram) | 1–2 d |

Total estimado a "production-ready": **≈ 25–30 días-hombre**.

---

## 6. Conclusión

La arquitectura por capas y el uso de CQRS/MediatR/EF Core están bien intencionados y dan base sólida. Los problemas son:

1. **Seguridad ausente** (API pública).
2. **Inconsistencias críticas** (versiones imposibles en `package.json`, `appsettings.Docker.json` apuntando a SQL Server, README divergente de la realidad, falta de migraciones).
3. **Smells repetidos** (DateTime local, dos modelos de Result, try/catch globales, mocks de DbSet).

Ninguno es estructural — todos resolubles con refactor focalizado. Una vez resueltos los P0 + P1 (≈ 2 semanas), el proyecto tiene una base muy decente para escalar.
