# Keyed Services (.NET 8+)

## What Are Keyed Services?

Keyed Services, introduced in **.NET 8**, allow you to register multiple implementations of the same interface and resolve them **by a key** (string or any object). This replaces the need for custom factories in many scenarios.

```
Before .NET 8 (Custom Factory):
  IServiceProvider → Factory → switch(key) → Implementation

.NET 8+ (Keyed Services):
  IServiceProvider → [FromKeyedServices("key")] → Implementation directly
```

---

## Basic Registration and Resolution

```csharp
// Register implementations with keys
builder.Services.AddKeyedScoped<INotificationSender, EmailSender>("email");
builder.Services.AddKeyedScoped<INotificationSender, SmsSender>("sms");
builder.Services.AddKeyedScoped<INotificationSender, PushSender>("push");
```

### Inject with [FromKeyedServices]

```csharp
[ApiController]
[Route("api/[controller]")]
public class NotificationsController : ControllerBase
{
    private readonly INotificationSender _emailSender;
    private readonly INotificationSender _smsSender;

    public NotificationsController(
        [FromKeyedServices("email")] INotificationSender emailSender,
        [FromKeyedServices("sms")] INotificationSender smsSender)
    {
        _emailSender = emailSender;
        _smsSender = smsSender;
    }

    [HttpPost("email")]
    public async Task<IActionResult> SendEmail(SendRequest request)
    {
        await _emailSender.SendAsync(request.To, request.Message);
        return Ok();
    }

    [HttpPost("sms")]
    public async Task<IActionResult> SendSms(SendRequest request)
    {
        await _smsSender.SendAsync(request.To, request.Message);
        return Ok();
    }
}
```

### Resolve Manually with IServiceProvider

```csharp
public class NotificationService
{
    private readonly IServiceProvider _serviceProvider;

    public NotificationService(IServiceProvider serviceProvider)
        => _serviceProvider = serviceProvider;

    public async Task SendAsync(string channel, string to, string message)
    {
        var sender = _serviceProvider.GetRequiredKeyedService<INotificationSender>(channel);
        await sender.SendAsync(to, message);
    }
}
```

---

## All Lifetime Options

```csharp
// Transient — new instance every time
builder.Services.AddKeyedTransient<ICache, InMemoryCache>("memory");

// Scoped — one instance per request
builder.Services.AddKeyedScoped<ICache, RedisCache>("redis");

// Singleton — one instance for app lifetime
builder.Services.AddKeyedSingleton<ICache, DistributedCache>("distributed");
```

---

## Using Enums as Keys

Keys don't have to be strings — use enums for type safety:

```csharp
public enum StorageProvider
{
    Local,
    Azure,
    Aws
}

// Register with enum keys
builder.Services.AddKeyedScoped<IFileStorage, LocalFileStorage>(StorageProvider.Local);
builder.Services.AddKeyedScoped<IFileStorage, AzureBlobStorage>(StorageProvider.Azure);
builder.Services.AddKeyedScoped<IFileStorage, AwsS3Storage>(StorageProvider.Aws);

// Inject with enum
public class UploadController : ControllerBase
{
    private readonly IFileStorage _storage;

    public UploadController(
        [FromKeyedServices(StorageProvider.Azure)] IFileStorage storage)
        => _storage = storage;

    [HttpPost]
    public async Task<IActionResult> Upload(IFormFile file)
    {
        var path = await _storage.UploadAsync(file.OpenReadStream(), file.FileName);
        return Ok(new { path });
    }
}
```

---

## Real-World Example: Database per Tenant

```csharp
// Register different DbContexts for different databases
builder.Services.AddKeyedScoped<AppDbContext>("primary", (sp, key) =>
{
    var options = new DbContextOptionsBuilder<AppDbContext>()
        .UseSqlServer(sp.GetRequiredService<IConfiguration>()
            .GetConnectionString("PrimaryDb"))
        .Options;
    return new AppDbContext(options);
});

builder.Services.AddKeyedScoped<AppDbContext>("readonly", (sp, key) =>
{
    var options = new DbContextOptionsBuilder<AppDbContext>()
        .UseSqlServer(sp.GetRequiredService<IConfiguration>()
            .GetConnectionString("ReadOnlyDb"))
        .Options;
    return new AppDbContext(options);
});

// Read service uses read replica
public class ProductQueryService
{
    private readonly AppDbContext _context;

    public ProductQueryService(
        [FromKeyedServices("readonly")] AppDbContext context)
        => _context = context;

    public async Task<List<ProductDto>> GetAllAsync()
        => await _context.Products
            .AsNoTracking()
            .Select(p => new ProductDto(p.Id, p.Name, p.Price))
            .ToListAsync();
}

// Write service uses primary database
public class ProductCommandService
{
    private readonly AppDbContext _context;

    public ProductCommandService(
        [FromKeyedServices("primary")] AppDbContext context)
        => _context = context;

    public async Task<int> CreateAsync(CreateProductRequest request)
    {
        var product = new Product { Name = request.Name, Price = request.Price };
        _context.Products.Add(product);
        await _context.SaveChangesAsync();
        return product.Id;
    }
}
```

---

## Keyed Services with Configuration

Resolve the key from configuration at runtime:

```json
{
  "PaymentProvider": "stripe"
}
```

```csharp
builder.Services.AddKeyedScoped<IPaymentGateway, StripeGateway>("stripe");
builder.Services.AddKeyedScoped<IPaymentGateway, PayPalGateway>("paypal");
builder.Services.AddKeyedScoped<IPaymentGateway, SquareGateway>("square");

// Register a non-keyed service that resolves based on config
builder.Services.AddScoped<IPaymentGateway>(sp =>
{
    var provider = sp.GetRequiredService<IConfiguration>()["PaymentProvider"]!;
    return sp.GetRequiredKeyedService<IPaymentGateway>(provider);
});
```

---

## Keyed Services vs Factory Pattern

```csharp
// ❌ Before .NET 8: Custom factory needed
public class SenderFactory
{
    private readonly IServiceProvider _sp;
    public SenderFactory(IServiceProvider sp) => _sp = sp;

    public INotificationSender Create(string channel) => channel switch
    {
        "email" => _sp.GetRequiredService<EmailSender>(),
        "sms" => _sp.GetRequiredService<SmsSender>(),
        _ => throw new ArgumentException($"Unknown: {channel}")
    };
}

// ✅ .NET 8+: Keyed services — no factory needed
builder.Services.AddKeyedScoped<INotificationSender, EmailSender>("email");
builder.Services.AddKeyedScoped<INotificationSender, SmsSender>("sms");

// Resolve directly
var sender = sp.GetRequiredKeyedService<INotificationSender>("email");
```

| Aspect                  | Factory Pattern             | Keyed Services (.NET 8+)    |
|------------------------|-----------------------------|-----------------------------|
| Setup complexity        | More code (factory class)  | One-liner registration      |
| Runtime key resolution  | Manual switch/dictionary   | Built into DI container     |
| Type safety             | Custom validation          | Compile-time with enums     |
| Testability             | Mock the factory           | Mock the service directly   |
| .NET version            | Any                        | .NET 8+                     |
| Complex creation logic  | Better suited              | Simple key-to-type mapping  |

---

## Accessing the Key Inside a Service

The service itself can know which key was used to resolve it via `IServiceProviderIsKeyedService`:

```csharp
public class CacheService : ICache
{
    private readonly string _prefix;

    public CacheService([ServiceKey] string key)
    {
        _prefix = key; // Receives the key used to resolve this instance
    }

    public async Task<T?> GetAsync<T>(string cacheKey)
    {
        var fullKey = $"{_prefix}:{cacheKey}";
        // Use fullKey for cache lookup...
    }
}

builder.Services.AddKeyedScoped<ICache, CacheService>("products");
builder.Services.AddKeyedScoped<ICache, CacheService>("orders");
// "products" instance gets _prefix = "products"
// "orders" instance gets _prefix = "orders"
```

---

## Summary

| Concept                     | Description                                       |
|----------------------------|---------------------------------------------------|
| Keyed Services              | Register multiple implementations with a key      |
| `AddKeyedScoped<T>`         | Register with a key and scoped lifetime           |
| `[FromKeyedServices("k")]`  | Inject a specific keyed implementation            |
| `GetRequiredKeyedService`   | Resolve by key from IServiceProvider              |
| `[ServiceKey]`              | Access the key inside the resolved service        |
| Enum keys                   | Type-safe alternative to string keys              |
| Replaces factories          | Simpler than custom factory classes               |
| .NET 8+ only                | Not available in earlier versions                 |
