# Dependency Injection — Quick Revision Cheat Sheet

## Service Lifetimes
```csharp
builder.Services.AddTransient<IService, Service>();    // New instance every time
builder.Services.AddScoped<IService, Service>();       // One per HTTP request
builder.Services.AddSingleton<IService, Service>();    // One for entire app lifetime
```

```
Transient  → Stateless services, lightweight (validators, mappers)
Scoped     → Per-request state (DbContext, UnitOfWork, user context)
Singleton  → Shared state, expensive to create (HttpClient, cache, config)

⚠ NEVER inject Scoped into Singleton — causes captive dependency!
```

## Registration Patterns
```csharp
// Interface → Implementation
builder.Services.AddScoped<IProductService, ProductService>();

// Multiple implementations
builder.Services.AddScoped<INotifier, EmailNotifier>();
builder.Services.AddScoped<INotifier, SmsNotifier>();
// Inject: IEnumerable<INotifier> → gets all

// Factory registration
builder.Services.AddScoped<IService>(sp => {
    var config = sp.GetRequiredService<IConfiguration>();
    return new Service(config["ApiKey"]!);
});

// Try-add (won't override existing)
builder.Services.TryAddScoped<IService, Service>();
```

## Interface Segregation (ISP)
```csharp
// BAD: one fat interface
public interface IService { Create(); Read(); Update(); Delete(); Export(); Import(); }

// GOOD: segregated interfaces
public interface IProductReader { Task<Product?> GetByIdAsync(int id); }
public interface IProductWriter { Task CreateAsync(Product p); }
// Classes implement only what they need
```

## Factory Pattern with DI
```csharp
builder.Services.AddScoped<EmailNotifier>();
builder.Services.AddScoped<SmsNotifier>();
builder.Services.AddScoped<Func<string, INotifier>>(sp => key => key switch {
    "email" => sp.GetRequiredService<EmailNotifier>(),
    "sms"   => sp.GetRequiredService<SmsNotifier>(),
    _ => throw new ArgumentException($"Unknown: {key}")
});
```

## Keyed Services (.NET 8+)
```csharp
builder.Services.AddKeyedScoped<INotifier, EmailNotifier>("email");
builder.Services.AddKeyedScoped<INotifier, SmsNotifier>("sms");

public class OrderService([FromKeyedServices("email")] INotifier notifier) { }
```

## Constructor Injection (Primary Constructors)
```csharp
public class ProductService(
    IProductRepository repo,
    IMapper mapper,
    ILogger<ProductService> logger) : IProductService
{
    public async Task<ProductDto?> GetByIdAsync(int id) {
        logger.LogInformation("Getting product {Id}", id);
        var product = await repo.GetByIdAsync(id);
        return mapper.Map<ProductDto>(product);
    }
}
```

## Common Mistakes
```
❌ Scoped service injected into Singleton     → Captive dependency
❌ Using service locator (GetService in code)  → Hidden dependencies
❌ new-ing up services instead of injecting    → Untestable
❌ Injecting too many dependencies (>5)        → Class does too much
✅ Depend on abstractions (interfaces), not concrete classes
```
