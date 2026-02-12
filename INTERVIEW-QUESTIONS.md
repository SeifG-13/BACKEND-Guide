# .NET Backend Developer — Complete Interview Questions

---

## C# Fundamentals

**Q: Record vs Class?** Records have value-based equality, `with` expressions, and immutability by default. Classes use reference equality. Use records for DTOs and value objects.

**Q: What does `async/await` do?** Releases the thread during I/O so it can serve other requests. `await` pauses execution without blocking. Never use `.Result`/`.Wait()` (deadlock). `Task.WhenAll` for parallel. `ConfigureAwait(false)` in libraries.

**Q: Deferred execution in LINQ?** Queries execute when enumerated (foreach, ToList), not when defined. The query is re-evaluated each time. `ToList()` materializes results.

---

## ASP.NET Core

**Q: Why does middleware order matter?** Each middleware only sees what previous middleware has done. `UseAuthentication` must come before `UseAuthorization`. `UseExceptionHandler` should be first to catch all errors.

**Q: What does [ApiController] do?** Auto model validation (400 on invalid), auto `[FromBody]` binding, ProblemDetails error responses, requires attribute routing.

**Q: IOptions vs IOptionsSnapshot vs IOptionsMonitor?** `IOptions<T>`: singleton, read once at startup. `IOptionsSnapshot<T>`: scoped, refreshes per request. `IOptionsMonitor<T>`: singleton but detects config changes.

---

## Entity Framework Core

**Q: N+1 problem?** Loading a list (1 query) then lazy-loading each item's related data (N queries). Fix: `.Include()` (eager), `.Select()` (projection), `.AsSplitQuery()`.

**Q: AsNoTracking vs tracked?** `AsNoTracking()` skips change tracking — faster for read-only. Tracked queries allow `SaveChanges()` to detect modifications. Always use `AsNoTracking` for reads that don't need updates.

**Q: ExecuteUpdateAsync/ExecuteDeleteAsync?** EF Core 7+ bulk operations that run directly in the database without loading entities into memory. Much faster for mass updates/deletes.

---

## Design Patterns

**Q: CQRS?** Command Query Responsibility Segregation — separate models for reads (queries) and writes (commands). Optimize each independently. Doesn't require separate databases.

**Q: Aggregate Root?** Entry point entity in a cluster of related entities. External code accesses only the root. Example: `Order` is root, `OrderItem` is internal. Ensures business invariants are enforced.

**Q: Clean Architecture dependency rule?** Inner layers never depend on outer layers. Domain has zero dependencies. Infrastructure implements interfaces defined in Application.

---

## Dependency Injection

**Q: Service lifetimes?** Transient (new every injection), Scoped (per HTTP request), Singleton (one for app). Never inject Scoped into Singleton (captive dependency).

**Q: How to use Scoped in BackgroundService?** Inject `IServiceScopeFactory`, create a scope per cycle, resolve Scoped services from the scope, dispose the scope after.

---

## Authentication & Security

**Q: JWT structure?** Three parts: Header (algorithm), Payload (claims: user ID, roles, expiry), Signature (verification). Base64-encoded, not encrypted — don't put sensitive data in payload.

**Q: OAuth 2.0 Authorization Code Flow?** App redirects to auth server → user logs in → auth server returns code → app exchanges code for tokens server-to-server → receives access + ID tokens.

**Q: SQL Injection prevention?** Always parameterized queries. EF Core does this by default. `FromSqlRaw` with `{0}` is safe. String interpolation in SQL is NEVER safe.

**Q: BCrypt vs SHA256 for passwords?** SHA256 is fast (billions/sec brute force possible). BCrypt is intentionally slow (adjustable work factor), includes salt automatically. Always use BCrypt/Argon2.

---

## Caching

**Q: In-Memory vs Redis?** In-Memory: per-server, fast, lost on restart. Redis: shared across servers, survives restarts, pub/sub, data structures. Use Redis for scaled-out deployments.

**Q: Cache stampede?** Popular cache expires → many concurrent DB hits. Fix: `GetOrCreateAsync` (one thread fetches), `SemaphoreSlim` lock, or early refresh before expiry.

---

## Database Advanced

**Q: Clustered vs Non-Clustered index?** Clustered physically sorts table data (one per table, usually PK). Non-clustered is a separate structure with pointers (multiple per table).

**Q: ACID?** Atomicity (all or nothing), Consistency (valid states), Isolation (no interference), Durability (committed data persists).

**Q: Connection pooling?** Reusing DB connections instead of creating new ones. ADO.NET pools by default. `AddDbContextPool` also pools DbContext instances. Always dispose properly to return connections.

---

## Real-Time Communication

**Q: SignalR vs WebSocket?** WebSocket is raw protocol (manual everything). SignalR adds: auto-reconnect, RPC hubs, groups, user tracking, transport fallback (SSE, Long Polling), Redis backplane for scaling.

**Q: How to scale SignalR?** Redis backplane: `AddSignalR().AddStackExchangeRedis()`. Without it, each server instance only knows its own connections. Redis forwards messages to all instances.

---

## Microservices

**Q: CAP Theorem?** In distributed systems, pick two: Consistency, Availability, Partition Tolerance. Since partitions are inevitable, choose CP (consistent, may reject) or AP (available, may be stale). Most choose AP with eventual consistency.

**Q: Saga Pattern?** Manages distributed transactions as a sequence of local transactions with compensating actions. If step 3 fails, undo steps 1 and 2. Choreography (event-based) or Orchestration (coordinator).

**Q: Outbox Pattern?** Saves entity + event in one DB transaction. Background worker publishes events from outbox table to message broker. Solves the dual-write problem (DB save + event publish).

**Q: API Gateway?** Single entry point handling: routing, authentication, rate limiting, SSL termination, response caching, request aggregation. Backend services are internal only.

---

## API Protocols

**Q: REST vs gRPC vs GraphQL?** REST: public APIs, simple CRUD, JSON. gRPC: internal service-to-service, binary/fast, streaming. GraphQL: flexible queries, client picks fields, single endpoint. They complement each other.

**Q: HTTP/2 vs HTTP/3?** HTTP/2: TCP, multiplexed but TCP HOL blocking. HTTP/3: QUIC (UDP), no HOL blocking across streams, 0-RTT connection, survives WiFi→4G switch.

**Q: AMQP message acknowledgment?** Consumer sends ACK after successful processing → message removed. If consumer crashes before ACK, message redelivered. Without ACK (auto-ack), messages can be lost.

---

## Cloud & DevOps

**Q: Liveness vs Readiness?** Liveness: "is the app running?" (restart if not). Readiness: "can it handle requests?" (stop routing if not). App can be alive but not ready (e.g., DB is down).

**Q: Multi-stage Docker build?** SDK image (large) compiles code. Runtime image (small) runs it. `COPY --from=build` transfers artifacts. Final image is smaller, faster, more secure.

**Q: Zero-downtime deployment?** Deployment slots (swap staging ↔ production), rolling updates, blue-green deployments. Health checks ensure only healthy instances receive traffic.
