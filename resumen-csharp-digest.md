# C# Digest — resumen de tus 232 correos

**Qué he revisado:** todos los correos de `jakub@csharpdigest.net` en tu Gmail: **232 emails**, del **12 may 2022** al **13 dic 2026**.  
**Reparto:** 2022: 33 · 2023: 47 · 2024: 51 · 2025: 51 · 2026: 50.

> **Nota de cobertura:** la numeración visible va de `#415` a `CD#638`. En 2023 (~#440–#483) los asuntos dejaron de incluir el número; además hay 7 números repetidos (429–435) por el cambio de formato, y **falta el #494**. Aun así, el índice reconstruye los 232 correos: ver `indice-csharp-digest.md`.

---

## 1. Cómo es el newsletter (lo que conviene saber)

- **Autor:** Jakub Chodounsky (Bonobo Press, Wellington, NZ). Es **curación**, no contenido original: enlaza artículos de otros y los resume.
- **Cadencia:** semanal, domingo entre 13:21 y 14:35 (hora Colombia), con algún lunes. Estructura fija: **1 artículo destacado + 3–5 enlaces** con tiempo de lectura y autor, un patrocinador, “lo más popular del número anterior” y las newsletters hermanas (Programming Digest, React Digest, Leadership in Tech).
- **Evolución:** en 2022 era texto plano, saludo personal de Jakub y blurbs de 1–2 líneas. Desde 2024–2026 usa resúmenes de 4–5 líneas, tiempos de lectura y portada. Los números 2022 son “cápsulas de tiempo” (.NET 6/7); para aprender lo vigente, prioriza **2025–2026**.
- **Sesgo editorial:** .NET de producción, rendimiento, memoria, internals y backend. Poca moda y poca teoría; casi todo es “esto me pasó en un sistema real”. Muy poca cobertura de móvil, juegos o escritorio.
- **Ritmo anual reconocible:** en noviembre llega “Announcing .NET X”; después, “performance edition”, “upgrading without surprises” y “runtime features”; en enero, “the best C# articles of the year”. Los temas van en **oleadas de 4–8 semanas** (async → memoria → EF Core → mensajería → versión de .NET).

---

## 2. Los pilares técnicos (lo que el newsletter te quiere enseñar)

### Async y concurrencia
- `async/await` **no crea hilos**: libera el hilo mientras espera I/O. “There Is No Thread” (mar 2023).
- **`async` no significa escalable** (#598) y **no protege estado compartido** (#618): dos tareas pueden corromper el mismo archivo/dato. La sincronización es otra decisión.
- Si no haces `await`, **alguien debe observar la `Task`**: revisa `IsCompleted`, cancelación y excepciones; una excepción no observada se pierde (#632).
- `Task.WhenAll` para I/O concurrente; `Parallel.ForEachAsync` para CPU; **Channels** para productor/consumidor (#591, #569); **`IAsyncEnumerable`** para streaming sin cargar todo en memoria (#609).
- Sincronización: `lock`/`Monitor` son síncronos; **`SemaphoreSlim`** es el que se lleva bien con async; locks **cortos** y nunca `await` dentro del lock (#600). Entre instancias, un lock en proceso no sirve: hace falta lock distribuido (#638).
- .NET 11 mueve la máquina de estados de `async` al runtime (**runtime async**): menos overhead, misma semántica (#623, #636).

### Memoria y GC
- El GC libera **memoria administrada**, no handles de archivo, conexiones ni memoria nativa: para eso existe `IDisposable`/`using` (#579). Los finalizers son un último recurso y son traicioneros (#546).
- Lo caro no es “tener objetos”, sino **promocionar** objetos y **coleccionar de más**: gen0 barata, gen1/2 y LOH caras; picos de latencia por colecciones frecuentes (#616).
- Receta práctica: `Span`/`ReadOnlySpan`, `ArrayPool`, `stackalloc`, `struct` cuando toque, `ValueTask` en rutas calientes, lambdas `static`, pre-dimensionar colecciones y `StringBuilder` (#607, #571, #592, #549).
- Las **fugas clásicas** son eventos y referencias estáticas: Weak Events / WeakReference (#564; “The Weak Event Pattern”, sep 2023). “Raiders of the lost root” (jun 2023) es la lectura canónica.
- Para lectura intensiva: `FrozenDictionary` e inmutables; entender el hash y la anatomía del `Dictionary` da más rendimiento que cambiar de colección (#528, #524, #566).

### Rendimiento y medición
- **Mide antes de optimizar**: BenchmarkDotNet, no `Stopwatch` en Debug; “How not to benchmark” (#515) es obligatorio.
- Las mejoras grandes suelen venir de **menos asignaciones, menos round-trips y menos locks**, no de micro-trucos.
- Aprovecha lo que ya hace la plataforma: **PGO dinámico** y tiered JIT (#500, #556), AOT/trimming para arranque y tamaño (#560), y las “performance editions” de cada .NET (#574, #626).
- Caching: memoria → Redis → HTTP. `HttpClient` **no cachea por defecto**; hay que implementar RFC 7234 o usar una librería (#600). El problema difícil no es cachear, es **invalidar** (#597).
- **Cache stampede**: muchas peticiones fallan a la vez y todas golpean el origen; se arregla con single-flight, jitter y expiración temprana (#617).

### EF Core y datos
- `DbContext` **ya es** repositorio + unidad de trabajo: envolverlo en otro repositorio suele añadir ceremonia, no valor (#580, #613). Tenlo cerca de los casos de uso.
- **N+1** es el bug de rendimiento número uno: 200 filas pueden generar 201 queries. Aparece en lazy loading, bucles con queries, serializadores y bucles de escritura. Se combate **contando queries** (interceptor) y poniendo un presupuesto en tests (#616).
- Para volumen: `AddRange` + **un** `SaveChangesAsync` (batching), `ExecuteUpdate`/`ExecuteDelete` en servidor y, si hace falta, bulk extensions (#613, #429).
- Transacciones: `SaveChanges` ya es transaccional; para varios pasos, transacción explícita. El **outbox** va en la misma transacción que el dato (#496, #613).
- Funciones modernas: columnas JSON, filtros globales (multi-tenant), soft delete, `TimeProvider` para testear el reloj (#539, #618, #498).
- Tests de integración contra base real (Testcontainers) encuentran lo que los mocks esconden (#522, #613).

### ASP.NET Core y HTTP
- **El orden del middleware es comportamiento**: cada uno puede cortar el pipeline; no pongas trabajo pesado antes de routing/auth (#628, #550).
- Errores: `ProblemDetails` y excepciones **sin filtrar** stack traces ni detalles internos (#492, #601).
- Auth: cookies vs tokens, OAuth/OIDC con PKCE y **passkeys/WebAuthn** (#511, #621).
- Infraestructura: Kestrel (#586), `HttpClientFactory` y pooling de conexiones (may 2023), gRPC (#572), SignalR, YARP/BFF (#555).
- Protección: rate limiting (#436), output caching, health checks, feature flags (sep 2023). En APIs, **idempotency keys** para evitar duplicados por reintentos (#618).

### Arquitectura y patrones
- Regla de oro de Clean/Hexagonal/Onion: **las dependencias apuntan hacia dentro**, al dominio (#638).
- **Vertical slices** (por feature) suele ganar a capas técnicas en velocidad de cambio (#596).
- **Monolito modular primero**; microservicios cuando la escala organizativa o técnica lo exija. Los patrones (CQRS, Event Sourcing, Outbox, Saga, Actor, Observer, Memento, Visitor) son vocabulario, no objetivos (#485, #562, #516).
- El **over-engineering** es un riesgo real (#523). El patrón más caro es el que no necesitas.
- DI: conoce singleton/scoped/transient y las **dependencias cautivas**; el lifetime “pooled” es un experimento útil, no la norma (#554, #555).
- Los **architectural tests** hacen cumplir las fronteras mejor que un diagrama (#604).

### Sistemas distribuidos y mensajería
- **Una cola es un amortiguador, no una bomba**: absorbe picos, no acelera el trabajo (#633).
- Queue (punto a punto) vs topic (pub/sub) (#599).
- **Exactly-once no existe de extremo a extremo**: entrega at-least-once + consumidores **idempotentes** + registro de mensajes procesados (#638).
- **Outbox** resuelve el lado productor (dato y mensaje en la misma transacción); el consumidor necesita su propia deduplicación (#613, #638).
- Locks distribuidos (Redis/PostgreSQL) con expiración y **revalidación dentro del lock** (#638).
- Tolerancia a fallos: circuit breaker, retry con backoff + jitter, timeout y bulkhead (#559). Leader/follower y replicación (#594).

### Lenguaje C#
- **Records**: igualdad por valor, `with`, `init`; cuidado con colecciones dentro (comparan referencia) y con la herencia (#551, #567).
- **Primary constructors**: capturan parámetros y cambian el orden de inicialización; importa si el constructor base llama a miembros virtuales (#632).
- **Pattern matching**: list patterns (C# 11), property patterns, switch expressions; los **union types** llegan con C# 15 (#434, #518, #634).
- **Collection expressions** (C# 12), inline arrays, `required`, raw strings, interceptors (#505, #534; “.NET 8 Interceptors”, ago 2023).
- **LINQ**: ejecución diferida; `Select().Where()` vs `Where().Select()` no hacen el mismo trabajo; métodos poco conocidos (`Chunk`, `DistinctBy`, `MinBy`, `TryGetNonEnumeratedCount`…) y `foreach` sin allocaciones (#625, #592; “LINQ: Select.Where or Where.Select?”, jul 2023).
- Strings: UTF-16, surrogates, varios tipos de salto de línea (`ReplaceLineEndings`), `StringBuilder` para concatenación intensiva y `StringComparison.Ordinal` por defecto (#613, #565, #632).
- `lock` clásico vs el nuevo `System.Threading.Lock` de .NET 9 (#531).

### Plataforma .NET
- **Cadencia anual:** .NET 7 (2022), 8 LTS (2023), 9 STS (2024), 10 LTS (2025), 11 LTS (2026). C# va pegado: C# 11/12/13/14/15.
- **Actualizar no es recompilar**: hay breaking changes que no aparecen en compilación (#630). Hazlo con pipeline canario y midiendo coste (#635).
- AOT/trimming: arranque y tamaño a cambio de reflexión y ecosistema (jul 2023, #560). Source generators e interceptors ayudan (ago 2023).
- Herramientas: `dotnet run archivo.cs` sin proyecto en .NET 10 (#579), **poda de NuGet** en .NET 10 (menos falsos positivos de vulnerabilidades y restores más rápidos, #613), nuevo modelo de build/ship (#585).
- UI: MAUI, Blazor (también sin Blazor, #570), WPF/WinForms siguen vivos; la estrategia GUI de Microsoft es errática (#603, #545).
- Contenedores: elige bien la imagen (alpine vs chiseled vs distroless) según glibc y tamaño (#568).

### Diagnóstico y observabilidad
- Logs, métricas y trazas son cosas distintas: logging estructurado y source-generated (#422), OpenTelemetry y trazas distribuidas (#423).
- **Dumps**: `dotnet-dump collect/analyze` captura el estado y el input que rompió el proceso; comandos SOS (`dumpheap`, `gcroot`) (#627). Un agente puede conducir el análisis si le das un playbook (#638).
- CPU/memoria: `dotnet-trace`, `dotnet-counters`, EventPipe, PerfView/ETW (#488; “Using PerfView…”, oct 2023). En producción, `MeterListener`/OpenTelemetry (#600).
- Depurar async colgado (“Waiting to never happen”, #417) y LINQ (#484) son clásicos del newsletter.

### Seguridad
- Secretos fuera del código: user-secrets en desarrollo, Key Vault/variables en producción (ene y nov 2023).
- No filtres excepciones ni stack traces al cliente (#601); `ProblemDetails` saneado.
- Supply chain: el 80 % del código es de terceros; SBOM y escaneo de dependencias (#579).
- Criptografía: prepárate para **post-cuántica** (ML-KEM/ML-DSA) (#584); cookies con flags y tamaño controlado (#489).
- Rate limiting también es seguridad (#436); passkeys reducen phishing (#621).

### IA y agentes (tema emergente 2024–2026)
- Empieza por **pgvector** si necesitas búsqueda vectorial; no todas las features de IA necesitan una base vectorial dedicada (#602). OCR/NER como pipelines de extracción (#593).
- Agentes = herramientas + **bucle con evaluador** + máximo de iteraciones + timeout (#632).
- Sirven para diagnóstico: pueden conducir `dotnet-dump` y el CLI de .NET si les das comandos y evidencia verificable (#615, #638).
- Para que escriban código a tu nivel: reglas explícitas, tests y revisión; escriben rápido, no necesariamente como tu equipo (#624).

---

## 3. Los mantras que se repiten (para recordar)

1. **Mide antes de optimizar**; el único benchmark honesto es el repetible.
2. **Menos asignaciones → menos GC → menos latencia.**
3. `async` no es un hilo, `await` no es magia y **async no da escalabilidad por sí solo**.
4. **Si no haces `await`, observa la `Task`.**
5. `Dispose` libera lo que el GC no puede.
6. **El GC no arregla fugas de eventos.**
7. **`DbContext` ya es repositorio y unidad de trabajo.**
8. **N+1 se combate contando queries**, no leyendo código.
9. **Exactly-once no existe**: haz consumidores idempotentes.
10. **La cola amortigua, no acelera.**
11. Cachear es fácil; **invalidar** es el problema.
12. **El orden de los middlewares es comportamiento**, no configuración.
13. **Las dependencias apuntan hacia dentro.**
14. **Monolito modular primero**; microservicios después.
15. **El patrón más caro es el que no necesitas.**
16. **Actualizar .NET no es recompilar**: es cambiar comportamiento.
17. La seguridad empieza por **no filtrar excepciones ni secretos**.
18. **Documenta tus reglas** para que la IA (y el equipo) escriban igual.

---

## 4. Línea temporal (contexto)

| Año | Plataforma | C# | Temas dominantes en tus correos |
|---|---|---|---|
| 2022 | .NET 6 → 7 | 10 → 11 | MAUI, minimal APIs, list patterns, rendimiento .NET 7, Azure |
| 2023 | .NET 8 | 12 | Primary constructors, collection expressions, Blazor United, AOT, “There Is No Thread” |
| 2024 | .NET 9 | 13 | MAUI perf, `Lock`, frozen collections, GC handles, Aspire, OAuth |
| 2025 | .NET 10 LTS | 14 | Rendimiento/GC, IA en .NET, `TimeProvider`, contraseñas sin password (passkeys), post-cuántica |
| 2026 | .NET 11 | 15 | **Runtime async**, union types, mensajería/outbox, idempotencia, agentes, upgrades |

---

## 5. Cómo estudiarlo sin ahogarte (plan de 4 semanas)

- **Semana 1 — Async y concurrencia:** #416 → #426 → #544 → #598 → #600 → #632. Escribe un ejemplo de `Channels` y otro de `SemaphoreSlim`.
- **Semana 2 — Memoria y rendimiento:** #616 → #571 → #549 → #607 → #515 → #626. Mide un bucle con BenchmarkDotNet antes/después de `Span`.
- **Semana 3 — Datos y web:** #616 (N+1) → #613 (outbox/bulk) → #580 (repositorio) → #628 (middleware) → #586 (Kestrel) → #560 (API perf). Cuenta las queries de un endpoint real.
- **Semana 4 — Arquitectura y distribuidos:** #596 → #587 → #599 → #633 → #638 → #617/#597 → #604. Dibuja tu sistema y marca dónde no hay idempotencia.
- **Rutina sostenible:** 1 correo por semana, solo el artículo destacado; convierte **un** enlace en código; guarda el resto en una lista “para cuando toque”. El newsletter es un índice, no un curso.

---

## 6. Sesgos y límites (para leerlo con criterio)

- Es **curación**: los resúmenes simplifican y a veces prometen más de lo que el artículo entrega.
- **Muy backend/.NET/rendimiento**; poco de móvil, juegos, escritorio o ciencia de datos.
- **Patrocinios frecuentes** (JetBrains, Telerik, etc.): sáltalos sin culpa.
- Los enlaces pueden envejecer; si un tema es clave, ve a la fuente original y a la documentación.
- El título no siempre refleja la profundidad: algunos “5 minutos” son charlas de 40.

---

**Archivos:** este resumen + `indice-csharp-digest.md` (los 232 correos, uno por línea, agrupados por año).
