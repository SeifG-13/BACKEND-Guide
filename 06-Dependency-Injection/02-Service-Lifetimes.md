# Service Lifetimes (Singleton, Scoped, Transient)

## The Three Lifetimes

When you register a service, you choose **how long** the DI container keeps it alive:

| Lifetime      | Created                     | Destroyed                    | Instances      |
|--------------|-----------------------------|------------------------------ |----------------|
| **Singleton** | Once (first request)        | When app shuts down           | 1 total        |
| **Scoped**    | Once per HTTP request       | When request ends             | 1 per request  |
| **Transient** | Every time it's requested   | When scope ends / GC collects | Many           |

---

## Singleton

**One instance** for the entire application lifetime. All requests share the same object.

```csharp
builder.Services.AddSingleton<ICacheService, MemoryCacheService>();
```

```
Request 1 ──→ MemoryCacheService (Instance A)
Request 2 ──→ MemoryCacheService (Instance A)  ← Same instance!
Request 3 ──→ MemoryCacheService (Instance A)  ← Same instance!
```

### Good For:
- **Caching** — in-memory cache shared across requests
- **Configuration** — settings that don't change
- **HTTP clients** — `HttpClient` wrappers
- **Thread-safe** stateless services

### Bad For:
- Services that hold **per-request state**
- Services that use **DbContext** (scoped lifetime)
- Services that are **not thread-safe**

```csharp
// ✅ Good singleton: stateless, thread-safe
public class PasswordHasher : IPasswordHasher
{
    public string Hash(string password) => BCrypt.HashPassword(password);
    public bool Verify(string password, string hash) => BCrypt.Verify(password, hash);
}

// ✅ Good singleton: shared cache
public class MemoryCacheService : ICacheService
{
    private readonly ConcurrentDictionary<string, object> _cache = new();
    public T? Get<T>(string key) => _cache.TryGetValue(key, out var val) ? (T)val : default;
    public void Set<T>(string key, T value) => _cache[key] = value!;
}

// ❌ Bad singleton: holds per-request state
public class UserContextService  // Each request has different user!
{
    public int CurrentUserId { get; set; }  // Shared across all requests = BUG
}
```

---

## Scoped

**One instance per HTTP request**. Every service in the same request gets the same instance. Different requests get different instances.

```csharp
builder.Services.AddScoped<IOrderService, OrderService>();
```

```
Request 1:
  Controller  ──→ OrderService (Instance A)
  Middleware   ──→ OrderService (Instance A)  ← Same for this request

Request 2:
  Controller  ──→ OrderService (Instance B)  ← New instance for new request
  Middleware   ──→ OrderService (Instance B)
```

### Good For:
- **DbContext** — one context per request (default)
- **Unit of Work** — one transaction per request
- **User-specific services** — current user context
- **Most business services**

```csharp
// ✅ Default for DbContext
builder.Services.AddDbContext<AppDbContext>();  // Scoped by default

// ✅ Business services
builder.Services.AddScoped<IOrderService, OrderService>();
builder.Services.AddScoped<IUnitOfWork, UnitOfWork>();

// ✅ Per-request state
builder.Services.AddScoped<ICurrentUserService, CurrentUserService>();
```

---

## Transient

**New instance every time** it's requested. Even within the same request, different injections get different instances.

```csharp
builder.Services.AddTransient<IEmailService, SmtpEmailService>();
```

```
Request 1:
  OrderService  ──→ SmtpEmailService (Instance A)
  UserService   ──→ SmtpEmailService (Instance B)  ← Different instance!

Request 2:
  OrderService  ──→ SmtpEmailService (Instance C)  ← New instance again
```

### Good For:
- **Lightweight, stateless** services
- Services that **should not share state**
- **Disposable** services that need fresh state
- Services with no expensive setup

```csharp
// ✅ Good transient: lightweight, stateless
builder.Services.AddTransient<IDateTimeProvider, DateTimeProvider>();
builder.Services.AddTransient<IGuidGenerator, GuidGenerator>();

// ✅ Good transient: each caller needs fresh state
builder.Services.AddTransient<IFileUploadHandler, FileUploadHandler>();
```

---

## Lifetime Comparison Visualization

```
App Starts
│
├── Request 1 ─────────────────────────────┐
│   ├── Singleton A (created)               │
│   ├── Scoped B (created)                  │
│   ├── Transient C (created)               │
│   ├── Transient D (created) ← new!        │
│   └── Scoped B (same as above)            │
│   └── Request 1 Ends → Scoped B disposed  │
│                                            │
├── Request 2 ─────────────────────────────┐│
│   ├── Singleton A (SAME instance)         ││
│   ├── Scoped E (NEW for this request)     ││
│   ├── Transient F (NEW)                   ││
│   └── Request 2 Ends → Scoped E disposed  ││
│                                            │
App Shuts Down → Singleton A disposed
```

---

## Captive Dependency Problem

**Never inject a shorter-lived service into a longer-lived one:**

```csharp
// ❌ DANGEROUS: Scoped service injected into Singleton
// The DbContext is captured and held forever — stale data, connection leaks!
builder.Services.AddSingleton<IProductCache, ProductCache>();

public class ProductCache : IProductCache
{
    private readonly AppDbContext _context;  // Scoped! Captured by Singleton!

    public ProductCache(AppDbContext context)  // Created once, held forever
    {
        _context = context;  // This DbContext will NEVER be disposed properly
    }
}

// ✅ FIX: Use IServiceScopeFactory to create fresh scopes
public class ProductCache : IProductCache
{
    private readonly IServiceScopeFactory _scopeFactory;

    public ProductCache(IServiceScopeFactory scopeFactory)
        => _scopeFactory = scopeFactory;

    public async Task<List<Product>> GetAllAsync()
    {
        using var scope = _scopeFactory.CreateScope();
        var context = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        return await context.Products.ToListAsync();
    }
}
```

### Allowed Dependency Directions

```
Singleton can inject:  Singleton only
Scoped    can inject:  Singleton, Scoped
Transient can inject:  Singleton, Scoped, Transient

Singleton ← Scoped    ❌ NEVER (captive dependency)
Singleton ← Transient ❌ Dangerous (transient becomes singleton)
```

---

## Choosing the Right Lifetime

```
Is it thread-safe, stateless, and expensive to create?
└── YES → Singleton

Does it need per-request state (DbContext, user context)?
└── YES → Scoped

Is it lightweight with no shared state?
└── YES → Transient

Default choice when unsure?
└── Scoped (safest default)
```

### Quick Reference

| Service Type              | Lifetime        | Why                                    |
|--------------------------|-----------------|----------------------------------------|
| DbContext                 | **Scoped**      | One context per request                |
| Repository                | **Scoped**      | Shares DbContext with other repos      |
| Unit of Work              | **Scoped**      | One transaction per request            |
| Business services         | **Scoped**      | May use scoped dependencies            |
| Current user service      | **Scoped**      | Per-request user context               |
| In-memory cache           | **Singleton**   | Shared across all requests             |
| Configuration/Options     | **Singleton**   | Read once, used everywhere             |
| HttpClient                | **Singleton**   | Reuse connections                      |
| Password hasher           | **Singleton**   | Stateless, thread-safe                 |
| Email sender              | **Transient**   | Lightweight, no shared state           |
| Validators                | **Transient**   | Stateless, per-use                     |
| Logger                    | **Singleton**   | Thread-safe, shared                    |

---

## Validating Lifetimes

Enable scope validation in development to catch captive dependency issues:

```csharp
var builder = WebApplication.CreateBuilder(args);

// Automatically enabled in Development
// Throws if Singleton tries to consume Scoped
// builder.Host.UseDefaultServiceProvider(options =>
// {
//     options.ValidateScopes = true;
//     options.ValidateOnBuild = true;
// });
```

---

## Summary

| Lifetime      | Instance Count | Shared?            | Dispose                |
|--------------|----------------|--------------------|-----------------------|
| `Singleton`   | 1 total        | All requests       | App shutdown          |
| `Scoped`      | 1 per request  | Within request     | Request end           |
| `Transient`   | Every injection| Never shared       | Scope end / GC        |

**Golden rule:** A service should never depend on something with a shorter lifetime.
