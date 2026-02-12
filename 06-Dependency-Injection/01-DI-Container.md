# DI Container (builder.Services)

## What Is Dependency Injection?

Dependency Injection (DI) is a technique where an object **receives its dependencies** from the outside instead of creating them itself. This makes code loosely coupled, testable, and maintainable.

```csharp
// ❌ Without DI — tightly coupled
public class OrderService
{
    private readonly EmailService _emailService = new EmailService();  // Creates its own dependency
    private readonly AppDbContext _context = new AppDbContext();        // Hard to test, hard to swap
}

// ✅ With DI — loosely coupled
public class OrderService
{
    private readonly IEmailService _emailService;   // Receives dependency
    private readonly AppDbContext _context;

    public OrderService(IEmailService emailService, AppDbContext context)
    {
        _emailService = emailService;  // Injected from outside
        _context = context;
    }
}
```

---

## The DI Container

ASP.NET Core has a **built-in DI container** (`IServiceCollection`). You register services in `Program.cs` and the framework automatically injects them where needed.

```
1. REGISTER: Tell the container what services exist
   builder.Services.AddScoped<IOrderService, OrderService>();

2. RESOLVE: Container creates and injects automatically
   public class OrdersController(IOrderService service) { }
   // Container creates OrderService and passes it to the controller

3. DISPOSE: Container disposes services when their lifetime ends
```

---

## Registering Services

### Basic Registration

```csharp
var builder = WebApplication.CreateBuilder(args);

// Register interface → implementation
builder.Services.AddScoped<IUserService, UserService>();
builder.Services.AddScoped<IOrderService, OrderService>();
builder.Services.AddScoped<IProductService, ProductService>();

// Register concrete type (no interface)
builder.Services.AddScoped<AppDbContext>();

// Register with factory
builder.Services.AddScoped<IEmailService>(sp =>
{
    var config = sp.GetRequiredService<IConfiguration>();
    return new SmtpEmailService(config["Email:Host"]!, int.Parse(config["Email:Port"]!));
});
```

### Registration Methods

```csharp
// Three lifetime options (covered in detail in next file)
builder.Services.AddSingleton<IService, Implementation>();   // One instance forever
builder.Services.AddScoped<IService, Implementation>();      // One instance per request
builder.Services.AddTransient<IService, Implementation>();   // New instance every time

// Generic registration (open generics)
builder.Services.AddScoped(typeof(IRepository<>), typeof(Repository<>));
// IRepository<Product> → Repository<Product>
// IRepository<User> → Repository<User>
// Works for any T automatically

// Multiple implementations of same interface
builder.Services.AddScoped<INotificationService, EmailNotificationService>();
builder.Services.AddScoped<INotificationService, SmsNotificationService>();
builder.Services.AddScoped<INotificationService, PushNotificationService>();
// Inject IEnumerable<INotificationService> to get all three
```

---

## Injection Types

### Constructor Injection (Primary — Most Common)

```csharp
public class OrderService : IOrderService
{
    private readonly IOrderRepository _orderRepo;
    private readonly IEmailService _emailService;
    private readonly ILogger<OrderService> _logger;

    public OrderService(
        IOrderRepository orderRepo,
        IEmailService emailService,
        ILogger<OrderService> logger)
    {
        _orderRepo = orderRepo;
        _emailService = emailService;
        _logger = logger;
    }
}
```

### Primary Constructor (C# 12 — Concise)

```csharp
public class OrderService(
    IOrderRepository orderRepo,
    IEmailService emailService,
    ILogger<OrderService> logger) : IOrderService
{
    public async Task<OrderDto> GetByIdAsync(int id)
    {
        logger.LogInformation("Getting order {Id}", id);
        var order = await orderRepo.GetByIdAsync(id);
        return order.ToDto();
    }
}
```

### Method Injection ([FromServices])

```csharp
// Inject only for a specific action
[HttpGet("report")]
public IActionResult GetReport([FromServices] IReportService reportService)
{
    var report = reportService.Generate();
    return Ok(report);
}
```

---

## Resolving Services Manually

Sometimes you need to resolve services manually (avoid when possible):

```csharp
// From IServiceProvider
public class MyService
{
    private readonly IServiceProvider _serviceProvider;

    public MyService(IServiceProvider serviceProvider)
    {
        _serviceProvider = serviceProvider;
    }

    public void DoWork()
    {
        var emailService = _serviceProvider.GetRequiredService<IEmailService>();
        // GetRequiredService throws if not registered
        // GetService returns null if not registered
    }
}

// Create a scope (for background services)
public class BackgroundJob : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;

    public BackgroundJob(IServiceScopeFactory scopeFactory)
        => _scopeFactory = scopeFactory;

    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        using var scope = _scopeFactory.CreateScope();
        var dbContext = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        // Use dbContext within this scope...
    }
}
```

---

## Built-In Services

ASP.NET Core registers many services automatically:

```csharp
// These are available without explicit registration:
IConfiguration           // App configuration
IWebHostEnvironment      // Environment info
ILogger<T>               // Logging
IHttpContextAccessor     // Current HTTP context (needs AddHttpContextAccessor())
IServiceProvider         // Service locator
IServiceScopeFactory     // Create DI scopes
```

```csharp
// Enable IHttpContextAccessor
builder.Services.AddHttpContextAccessor();
```

---

## Clean Registration with Extension Methods

Avoid a bloated `Program.cs` by grouping registrations:

```csharp
// Extensions/ServiceRegistration.cs
public static class ServiceRegistration
{
    public static IServiceCollection AddApplicationServices(this IServiceCollection services)
    {
        services.AddScoped<IUserService, UserService>();
        services.AddScoped<IOrderService, OrderService>();
        services.AddScoped<IProductService, ProductService>();
        return services;
    }

    public static IServiceCollection AddInfrastructure(
        this IServiceCollection services, IConfiguration config)
    {
        services.AddDbContext<AppDbContext>(options =>
            options.UseSqlServer(config.GetConnectionString("Default")));

        services.AddScoped(typeof(IRepository<>), typeof(Repository<>));
        services.AddScoped<IUnitOfWork, UnitOfWork>();
        services.AddScoped<IEmailService, SmtpEmailService>();

        return services;
    }
}

// Program.cs — clean and organized
builder.Services.AddApplicationServices();
builder.Services.AddInfrastructure(builder.Configuration);
```

---

## Summary

| Concept                    | Description                                    |
|---------------------------|------------------------------------------------|
| DI Container               | `builder.Services` — registers and resolves services |
| Constructor Injection      | Dependencies passed via constructor (default)  |
| `AddSingleton`             | One instance for the app lifetime              |
| `AddScoped`                | One instance per HTTP request                  |
| `AddTransient`             | New instance every time                        |
| Open generics              | `typeof(IRepo<>), typeof(Repo<>))`            |
| Extension methods          | Group registrations for clean Program.cs       |
| `GetRequiredService<T>()`  | Manual resolution (throws if missing)          |
