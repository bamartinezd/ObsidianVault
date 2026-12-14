# The .NET Weekly (Milan Jovanović) — resumen de tus 227 correos

**Qué he revisado:** todos los correos de `milan@milanjovanovic.tech` en tu Gmail: **227 emails**, del **7 dic 2024** al **12 dic 2026**.  
**Reparto:** 2024: 12 · 2025: 122 · 2026: 93.

> **Clave para leerlo:** no son 227 artículos. Hay **64 reenvíos** del mismo artículo (se envía viernes/sábado y se repite lunes/martes), **44 correos promocionales** (43 asuntos distintos de lanzamientos de cursos y rebajas) y quedan **120 piezas editoriales distintas**. El índice completo está en `indice-milan-jovanovic.md`.

---

## 1. Cómo es el newsletter

- **Nombre real:** *The .NET Weekly*. Autor: **Milan Jovanović** (Niš, Serbia), conocido por su blog y sus cursos de arquitectura .NET.
- **Formato:** a diferencia de C# Digest, **trae el artículo completo dentro del email**, no solo enlaces. Estructura: bloque de patrocinadores → “Read on: my website / Read time: X minutes” → artículo con código → firma “Stay awesome! Milan”.
- **Cadencia:** envío principal **viernes/sábado de madrugada** (≈22:00–00:40 hora Colombia) y **reenvío lunes/martes** del mismo texto. En épocas de curso, varios correos promocionales entre semana.
- **Evolución:** 2024 arranca como embudo del **template de Clean Architecture** y su curso; 2025 es el año de **CQRS, DDD, mensajería, vertical slices y Aspire**; 2026 gira hacia **IA/agentes, .NET 10/11, EF 10/11, self-hosting y producto propio**.
- **Tono:** opinionado y práctico. Le gusta el “esto me pasó / esto cambié”, los refactors y las frases con tesis (“The Test Pyramid Is a Lie”, “DRY Is the Most Misunderstood Rule”, “Stop Conflating CQRS and MediatR”).

---

## 2. Los pilares técnicos (lo que enseña de verdad)

### Arquitectura: Clean, modular monolith y vertical slices
- **Clean Architecture no son cuatro carpetas**: es dirección de dependencias (hacia el dominio) y organización por casos de uso. Vertical slices y Clean **no son enemigos** (“Avoid These Costly Clean Architecture Mistakes”, dic 2024).
- En su app de referencia pasó de **32 proyectos en capas a 2 proyectos con vertical slices**. Un feature = comando + handler + endpoint **en un solo archivo**; menos navegación para humanos y para agentes (“Vertical Slices Aged Better…”, dic 2026).
- **Modular monolith**: límites por bounded context, APIs internas vs públicas, datos que no se comparten por atajo. Un límite mal puesto **no se puede deshacer** (“The Modular Monolith Boundary I Couldn't Take Back”, jun 2026).
- **Microservicios después**: cinco preguntas antes de partir; el monolito modular compra casi toda la autonomía sin el coste distribuido (“Should You Split That Into Microservices?”, ago 2026).
- **DDD práctico**: modelo rico > modelo anémico; invariantes en el dominio; value objects; domain events. El dominio no depende de EF ni de ASP.NET (“From Anemic Models to Behavior-Driven Models”, may 2025; “What Invariants Are”, may 2026).
- **Cada abstracción es un préstamo**: pagas intereses desde el día uno. Abstrae lo volátil (pasarela de pago, API externa), no lo estable (EF Core, `HttpClient`) (“The Real Cost of Abstractions in .NET”, ago 2025).

### CQRS, MediatR y mensajería in-process
- **CQRS ≠ MediatR**: CQRS es separar modelos de lectura y escritura; MediatR es un mediador in-process. Puedes hacer CQRS con `ICommandHandler`/`IQueryHandler` y DI, sin librería (“Stop Conflating CQRS and MediatR”, feb 2025).
- MediatR aporta pipeline behaviors, notificaciones y registro automático, pero **añade indirección**; si lo usas, define request y handler **en el mismo archivo** para que el código sea navegable.
- Domain events: dispatcher propio, publicar **después** de guardar, cuidado con la transacción y la consistencia.
- Aviso de 2025: **MediatR y MassTransit pasaron a licencia comercial**; revísalo antes de apostar la arquitectura (“MediatR and MassTransit Going Commercial”).

### Mensajería y sistemas distribuidos
- **Outbox**: guarda el mensaje en la misma transacción que el dato; un worker lo publica después. Polling es un buen comienzo; `FOR UPDATE SKIP LOCKED` permite **workers concurrentes** sin pisarse.
- Outbox da **at-least-once**: el mismo mensaje puede salir dos veces → **consumidores idempotentes** obligatorios (“Outbox Pattern in Postgres”, nov 2026).
- **Inbox**: el espejo del outbox en el consumidor. Inserta el mensaje con `ON CONFLICT (id) DO NOTHING`, y un proceso aparte lo procesa; centraliza la deduplicación (“Implementing the Inbox Pattern”, abr 2026).
- **Idempotent consumer**: alternativa descentralizada; cada handler comprueba si ya procesó el mensaje.
- **El orden no está garantizado** por defecto: partición por clave + un consumidor por partición, o versiones/secuencias (“Solving Message Ordering from First Principles”, ene 2026).
- **Sagas**: pasos compensables (Wolverine), no transacciones distribuidas (“Implementing the Saga Pattern With Wolverine”, abr 2026).
- Brokers vistos: **RabbitMQ, NATS JetStream, MassTransit, Wolverine**. El broker no arregla el diseño; la idempotencia sí.
- Locks distribuidos: Redis/Postgres, expiración y fencing; **no sustituyen** la idempotencia.
- Caché: Redis + HybridCache, invalidación distribuida, stampede; TTL con jitter (“Solving the Distributed Cache Invalidation Problem”, ene 2026).

### EF Core y PostgreSQL
- **`DbContext` no es thread-safe**: `Task.WhenAll` sobre el mismo contexto lanza “A second operation started…”. Solución: `IDbContextFactory<T>` y **un contexto por query**, con `AsNoTracking` (“DbContext is Not Thread-Safe”, dic 2025).
- **Query filters** globales y nombrados (EF 10), multi-tenant y soft delete; `IgnoreQueryFilters()` en tests/admin.
- **Bulk**: `ExecuteUpdate`/`ExecuteDelete` en servidor; `AddRange` + un `SaveChanges`; para volumen, COPY/bulk extensions (“Optimizing Bulk Database Updates”, mar 2026).
- **Split queries**: EF 11 elimina un JOIN redundante; `AsSplitQuery` cuando hay varias colecciones (“EF 11 Drops a Redundant Join…”, nov 2026).
- **Índices**: empieza por la query y `EXPLAIN ANALYZE`, no por la tabla. B-tree, index-only scan, **igualdad primero y luego rango/orden**, leftmost prefix. Un índice puede **empeorar otra query** (“From 17ms to 0.04ms”, ago 2026; “Adding an Index Made This Query Slower”, sept 2026).
- **Row-Level Security** en PostgreSQL con EF Core/Npgsql: el filtro de aplicación **no es** la frontera de seguridad (“PostgreSQL Row-Level Security…”, sept 2026).
- **Migraciones sin downtime**: expand/contract, columnas nulables, backfill por lotes (“Zero-Downtime Migrations Using Password Hashing”, ene 2026).
- Stored procedures/funciones con EF Core y PostgreSQL: no todo tiene que ser LINQ (“Using Stored Procedures and Functions…”, oct 2025).

### ASP.NET Core y APIs
- **Diseño REST**: recursos, verbos, status codes, idempotencia, paginación por cursor. Los 5 errores más comunes: rutas verbales, status incorrectos, filtros en el cliente, versionado prematuro, respuestas inconsistentes (“The 5 Most Common API Design Mistakes”, ago 2025).
- **Errores**: middleware global o `IExceptionHandler` + `ProblemDetails`; nunca stack traces al cliente (“Global Error Handling in ASP.NET Core”, jul 2025).
- **Timeouts**: si un endpoint no tiene timeout, una dependencia lenta te consume el pool (“Your ASP.NET Core Endpoints Don't Have a Timeout”, ago 2026).
- **Versionado**: último recurso. Primero diseña compatible: cambios aditivos, tolerancia al cambio (“API Versioning Should Be Your Last Resort”, may 2026).
- **Auth**: JWT, RBAC, 2FA, Keycloak/OIDC y **revocación de JWT antes de expirar** (denylist/versión) (“How to Revoke a JWT…”, oct 2026).
- **Tiempo real**: SSE y SignalR; SignalR escala con **backplane Redis** (“Scaling SignalR With a Redis Backplane”, mar 2026).
- **Minimal APIs, AOT, contenedores sin Dockerfile, `.slnx`**, trazabilidad con user context y OpenTelemetry + Grafana.

### Testing
- **La pirámide está desactualizada**: base fina de unitarios **puros** (15–25 %), grueso de **integración real** (60–70 %) y pocos E2E (“The Test Pyramid Is a Lie”, abr 2026).
- **Testcontainers** hace barato levantar PostgreSQL, RabbitMQ y Redis reales; el test host de Aspire monta el grafo completo.
- Unitarios solo para lógica pura y no trivial (value objects, cálculos, parsers). **Si un unitario necesita mocks de colaboradores, súbelo a integración.**
- Integration tests con HTTP, DB y auth reales: cazan routing, binding, transacciones y el clásico **handler sin `SaveChanges`**.
- **Architecture tests**: cinco tests para hacer cumplir límites entre módulos y capas (“5 Architecture Tests…”, mar 2026).
- Menos invariantes que recordar = menos bugs. Ese es el argumento central contra el mock por defecto.

### Rendimiento, caché y calidad
- Cada abstracción tiene un coste en complejidad, rendimiento y onboarding; el repositorio sobre EF suele ser ceremonia y esconde el plan de ejecución.
- **El orden de las columnas del índice** decide: el mismo esquema puede dar 436 ms o 0.04 ms según la query.
- **YARP vs Nginx**: mide; el proxy no es el cuello por defecto (“YARP vs Nginx”, may 2025).
- **“Filter early, JOIN later” es un mito**: el optimizador decide; mira el plan (“Debunking the… SQL Performance Myth”, jun 2025).
- **DRY mal entendido** acopla cosas que solo se parecen; duplicar dos veces es más barato que abstraer mal (“DRY Is the Most Misunderstood Rule”, jun 2026).

### C# y .NET moderno
- **Union types en C# 15 / .NET 11**: `public union Result<T>(T, Exception);`. Conjunto cerrado, conversión implícita, `switch` **exhaustivo sin `default`**; adiós a excepciones para control de flujo y a `OneOf` (“Union Types Are Finally Coming to C#”, may 2026; “Can C# 15 Union Types Replace the Result Pattern?”, nov 2026).
- **Primary constructors para DI**: menos ceremonia, pero cuidado con la captura y el ciclo de vida (“Why I Switched to Primary Constructors for DI”, abr 2026).
- **`dotnet run app.cs`**: scripts sin archivo de proyecto, con directivas NuGet; ideal para utilidades y prototipos (“Run C# Scripts…”, jun 2025; “Exploring C# File-based Apps”, nov 2025).
- **`.slnx`**: nuevo formato de solución, migración sencilla (“The New .slnx Solution Format”, dic 2025).
- **EF 10/11**: named query filters, `LeftJoin`/`RightJoin`, split queries sin JOIN redundante.
- **.NET 10/11**: LTS, runtime async, mejoras de proceso y rendimiento; contenedores sin Dockerfile.

### IA y agentes (2026)
- **Microsoft.Extensions.AI** como abstracción común de LLMs; GitHub Models + Aspire para prototipar (“Working with LLMs in .NET…”, ene 2025; “Building Generative AI Applications…”, ago 2025).
- **RAG**: empieza con **pgvector** o S3 Vectors; no toda feature de IA necesita una base vectorial dedicada (“Getting Started With PgVector”, mar 2026; “Semantic Search with Amazon S3 Vectors”, sept 2025).
- **Agentes de código**: vertical slices y contexto de repo reducen los archivos que abren y los errores; dales reglas, tests y límites (“Vertical Slices Aged Better…”, dic 2026).
- **La IA escribe rápido; alguien tiene que leer, verificar y mantener** (“The Test Pyramid Is a Lie” y el patrocinio de Sonar lo repiten).
- Casos prácticos: OCR/NER de recibos con IA local, port del runtime de Copilot a Rust, Claude Code en un VPS aislado.

### Carrera, producto y self-hosting
- **Escribir cada semana durante cuatro años compone**: el newsletter es a la vez contenido y embudo de cursos/productos (“Four Years of Writing Every Week”, sept 2026).
- **Sistema de diseño de un SaaS**, migración a Cloudflare con ahorro real, self-hosting con **Tailscale/Cloudflare Tunnel**.
- Reemplazar una herramienta de **590 $/año** por una app propia (y alternativas de 120–249 $): aprendes infraestructura de verdad, pero asumes mantenimiento.
- El “urge to build something” como motor; el coste oculto es operar lo que construyes.

---

## 3. Los mantras de Milan (para recordar)

1. **Clean Architecture no es una carpeta; es dirección de dependencias y casos de uso.**
2. **Vertical slices y Clean Architecture no son enemigos.**
3. **CQRS no es MediatR.**
4. **Cada abstracción es un préstamo: pagas intereses desde el día uno.**
5. **El repositorio sobre EF Core suele ser ceremonia; EF ya es tu abstracción de datos.**
6. **`DbContext` no es thread-safe: paraleliza con `IDbContextFactory`, no con `Task.WhenAll`.**
7. **La pirámide de tests está desactualizada: base fina de unitarios puros, grueso de integración real.**
8. **Si un unitario necesita mocks de colaboradores, súbelo a integración.**
9. **Outbox arregla el publisher; Inbox arregla el consumer.**
10. **At-least-once es la realidad; exactly-once es una propiedad del consumidor.**
11. **El orden de un mensaje no está garantizado si no lo diseñas.**
12. **El orden de las columnas del índice lo es todo.**
13. **Empieza por la query y `EXPLAIN ANALYZE`, no por la tabla.**
14. **Un índice puede hacer más lenta otra query.**
15. **Un endpoint sin timeout no está listo para producción.**
16. **El versionado de API es el último recurso.**
17. **DRY mal entendido acopla cosas que solo se parecen.**
18. **Los límites del modular monolith cuestan; algunos no se pueden deshacer.**
19. **La IA escribe rápido; alguien tiene que leer, verificar y mantener.**
20. **Documenta el contexto del repo para que los agentes no adivinen.**

---

## 4. Línea temporal (contexto)

| Año | Temas dominantes | Hitos |
|---|---|---|
| 2024 | Clean Architecture, modular monolith, Quartz | Lanza template gratuito y curso; 12 correos de arranque/embudo |
| 2025 | CQRS/MediatR, DDD, domain events, RabbitMQ, vertical slices, Aspire/Dapr, OpenTelemetry, Testcontainers | Lanza *Pragmatic REST APIs*; 122 correos (muchos reenvíos y promos) |
| 2026 | IA/agentes, .NET 10/11, EF 10/11, union types, Inbox/Outbox avanzado, PostgreSQL RLS, self-hosting/SaaS | *Pragmatic Self-Hosting*, plataforma de práctica, 93 correos |

---

## 5. Cómo estudiarlo sin ahogarte (plan de 4 semanas)

- **Semana 1 — Arquitectura:** “Avoid These Costly Clean Architecture Mistakes” → “The Modular Monolith Boundary…” → “Vertical Slice Architecture Is Easier Than You Think” → “Vertical Slices Aged Better…” → “Should You Split That Into Microservices?”. Dibuja tu sistema en módulos y marca límites.
- **Semana 2 — Datos y EF Core:** “DbContext is Not Thread-Safe” → “Named Query Filters” → “Optimizing Bulk Database Updates” → “From 17ms to 0.04ms” → “Adding an Index Made This Query Slower” → “PostgreSQL Row-Level Security”. Coge una query lenta y pásala por `EXPLAIN ANALYZE`.
- **Semana 3 — Mensajería:** “Stop Conflating CQRS and MediatR” → “Building a Custom Domain Events Dispatcher” → “The Idempotent Consumer Pattern” → “Implementing the Inbox Pattern” → “Outbox Pattern in Postgres” → “Solving Message Ordering”. Implementa un consumidor idempotente.
- **Semana 4 — APIs, testing y calidad:** “The 5 Most Common API Design Mistakes” → “Global Error Handling” → “Your Endpoints Don't Have a Timeout” → “API Versioning…” → “The Test Pyramid Is a Lie” → “5 Architecture Tests” → “The Real Cost of Abstractions”. Añade un timeout y un test de integración.
- **Rutina:** un artículo por semana, pero **ignora el reenvío de lunes/martes** y los correos de rebajas; implementa una idea por artículo.

---

## 6. Sesgos y límites (para leerlo con criterio)

- **Opinionado y personal**: muchas tesis son “esto me funcionó”, no leyes universales. Contrasta con tu contexto.
- **Componente comercial fuerte**: ≈1 de cada 5 correos es promocional; hay secuencias de 4–10 correos en lanzamientos y Black Friday. Sáltalos sin culpa.
- **Reenvíos**: el mismo artículo llega viernes/sábado y se repite lunes/martes. Si no lo sabes, parece que publica el doble.
- **Artículos completos en el email**, pero el código y los diagramas a veces solo están en la web; los enlaces pueden envejecer.
- **Muy centrado en arquitectura/backend/.NET moderno**; menos runtime, GC y low-level que C# Digest.
- **2024 es básicamente un embudo** de su curso de Clean Architecture; para contenido, empieza en 2025.
- Algunos artículos son introductorios y otros asumen .NET 8+; no todos tienen la misma profundidad.

---

**Archivos:** este resumen + `indice-milan-jovanovic.md` (los 227 correos, uno por línea, agrupados por año).
