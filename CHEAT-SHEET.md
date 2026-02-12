# .NET Backend Developer — Complete Quick Revision Cheat Sheet

---

## 1. C# Fundamentals
```csharp
// Records
public record ProductDto(string Name, decimal Price);
var copy = original with { Name = "New" };

// Nullable
string? nullable = null;
var len = nullable?.Length ?? 0;

// Async
await Task.WhenAll(task1, task2);       // Parallel
// NEVER .Result or .Wait()             // Deadlocks

// LINQ
products.Where(p => p.Price > 100).OrderBy(p => p.Name).Select(p => p.Name).ToList();

// Pattern matching
var result = obj switch { string s => s.Length, int i => i, _ => 0 };

// Generics
void Process<T>(T item) where T : class, IEntity, new() { }
```

---

## 2. ASP.NET Core
```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();                  // Register services
var app = builder.Build();
app.UseAuthentication();                            // Middleware ORDER MATTERS
app.UseAuthorization();
app.MapControllers();
app.Run();

// Middleware: ExceptionHandler → CORS → Auth → Authorization → Endpoints
```

---

## 3. API Development
```csharp
[ApiController] [Route("api/[controller]")]
public class ProductsController : ControllerBase {
    [HttpGet]        → Ok(list)              // 200
    [HttpGet("{id}")] → Ok(item) / NotFound() // 200 / 404
    [HttpPost]       → CreatedAtAction(...)   // 201
    [HttpPut("{id}")] → NoContent()           // 204
    [HttpDelete("{id}")] → NoContent()        // 204
}
// Validation: FluentValidation → RuleFor(x => x.Name).NotEmpty().MaximumLength(100);
```

---

## 4. Entity Framework Core
```csharp
// Setup
builder.Services.AddDbContext<AppDbContext>(o => o.UseSqlServer(connStr));

// Queries
await _db.Products.AsNoTracking().Where(p => p.IsActive).ToListAsync();          // Read-only
await _db.Products.Include(p => p.Category).FirstOrDefaultAsync(p => p.Id == id); // Eager load
await _db.Products.Select(p => new { p.Id, p.Name }).ToListAsync();              // Projection

// Bulk (EF 7+)
await _db.Products.Where(p => p.IsOld).ExecuteDeleteAsync();

// Migrations: dotnet ef migrations add Init → dotnet ef database update
```

---

## 5. Design Patterns
```
Repository     → Abstract data access behind interface
Unit of Work   → Single SaveChanges across multiple repos
CQRS           → Separate read/write models (Commands + Queries)
MediatR        → In-process mediator: Send(command) → Handler
Clean Arch     → Domain → Application → Infrastructure → Presentation
Vertical Slice → Organize by feature, not by layer
DDD            → Entities, Value Objects, Aggregates, Domain Events
```

---

## 6. Dependency Injection
```csharp
AddTransient<IService, Service>()     // New every time
AddScoped<IService, Service>()        // Per HTTP request (DbContext)
AddSingleton<IService, Service>()     // App lifetime (cache, config)
// ⚠ Never inject Scoped into Singleton (captive dependency)
// .NET 8: AddKeyedScoped<INotifier, EmailNotifier>("email")
```

---

## 7. DTOs & Mapping
```csharp
var dto = product.Adapt<ProductDto>();                    // Mapster
var dto = _mapper.Map<ProductDto>(product);               // AutoMapper
var dtos = _db.Products.ProjectToType<ProductDto>().ToListAsync(); // SQL-level
```

---

## 8. Authentication & Authorization
```csharp
// JWT: Header.Payload.Signature (base64)
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme).AddJwtBearer(...);

[Authorize]                          // Must be authenticated
[Authorize(Roles = "Admin")]         // Role-based
[Authorize(Policy = "CanEdit")]      // Policy-based
[AllowAnonymous]                     // Public

// OAuth 2.0: Authorization Code Flow → code → exchange for tokens
// Refresh tokens: short-lived access + long-lived refresh
```

---

## 9. Security
```csharp
// Password: BCrypt.Net.BCrypt.HashPassword(password, 12)
// SQL Injection: ALWAYS parameterized queries (EF does this)
// XSS: Razor auto-encodes, CSP headers, never Html.Raw(userInput)
// CORS: WithOrigins("https://myapp.com").AllowAnyMethod()
// Rate Limiting: AddFixedWindowLimiter("api", opt => { PermitLimit=100; Window=1min; })
// Secrets: User Secrets (dev), Azure Key Vault (prod), NEVER in code
```

---

## 10. Real-Time
```csharp
// SignalR
public class ChatHub : Hub {
    public async Task Send(string msg) => await Clients.All.SendAsync("Receive", msg);
}
app.MapHub<ChatHub>("/chatHub");
// Targets: All, Caller, Others, Group("room"), Client(id), User(userId)

// SSE: text/event-stream → server pushes
// WebSocket: raw full-duplex, custom protocol
```

---

## 11. Background Services
```csharp
public class Worker : BackgroundService {
    protected override async Task ExecuteAsync(CancellationToken ct) {
        while (!ct.IsCancellationRequested) { await DoWork(); await Task.Delay(5000, ct); }
    }
}
// Channel<T>: producer-consumer queue
// Hangfire: RecurringJob.AddOrUpdate("name", () => Method(), Cron.Daily);
// Domain Events: MediatR INotification → multiple handlers
```

---

## 12. Caching
```csharp
// In-Memory: _cache.GetOrCreateAsync("key", entry => { entry.AbsoluteExpiration=5min; return data; })
// Redis: _cache.SetStringAsync("key", json, new() { AbsoluteExpiration = 10min })
// Output Cache (.NET 7+): [OutputCache(PolicyName="products")] + EvictByTagAsync("products")
// Compression: AddResponseCompression → Brotli + Gzip
```

---

## 13. Database Advanced
```sql
-- Indexing: CREATE INDEX IX_Email ON Users(Email) INCLUDE(Name);
-- Transactions: BEGIN TRAN → operations → COMMIT/ROLLBACK
-- ACID: Atomicity, Consistency, Isolation, Durability
```
```csharp
// Optimistic concurrency: [Timestamp] + DbUpdateConcurrencyException
// Connection pooling: AddDbContextPool<AppDbContext>(o => ..., poolSize: 128)
// Compiled queries: EF.CompileAsyncQuery((db, id) => db.Products.First(p => p.Id == id))
```

---

## 14. Cloud & Deployment
```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build    # Build stage
FROM mcr.microsoft.com/dotnet/aspnet:8.0           # Runtime stage (small)
```
```yaml
# CI/CD: restore → build → test → publish → deploy
# Health: /health/live (restart) vs /health/ready (remove from LB)
# Azure: App Service (host) + SQL (db) + Blob (files) + Key Vault (secrets)
```

---

## 15. Microservices
```
Communication:  REST (public) | gRPC (internal) | RabbitMQ (async)
CAP Theorem:    Pick CP or AP (most choose AP + eventual consistency)
API Gateway:    Single entry point → auth + rate limit + routing (YARP)
Saga Pattern:   Distributed transactions via compensating actions
Outbox Pattern: Save entity + event in one DB transaction → publish later
Service Discovery: Docker DNS / Consul / Kubernetes DNS
```

---

## 16. API Protocols
```
REST       → HTTP + JSON, CRUD, most common
GraphQL    → Single endpoint, client picks fields
gRPC       → Protobuf + HTTP/2, fast, streaming
WebSocket  → Full-duplex, persistent, real-time
AMQP       → Message queuing (RabbitMQ), async
HTTP/2     → Multiplexed, binary, header compression
HTTP/3     → QUIC (UDP), 0-RTT, no TCP HOL blocking
```
