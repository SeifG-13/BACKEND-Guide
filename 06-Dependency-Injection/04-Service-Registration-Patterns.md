# Service Registration Patterns

## Why Registration Patterns Matter

As your application grows, `Program.cs` can become a messy list of `builder.Services.AddScoped<...>()` calls. Registration patterns keep DI configuration **organized, maintainable, and discoverable**.

---

## Extension Method Pattern (Most Common)

Group related registrations into static extension methods:

```csharp
// Extensions/ServiceCollectionExtensions.cs
public static class ServiceCollectionExtensions
{
    public static IServiceCollection AddApplicationServices(this IServiceCollection services)
    {
        services.AddScoped<IProductService, ProductService>();
        services.AddScoped<IOrderService, OrderService>();
        services.AddScoped<ICategoryService, CategoryService>();
        return services;
    }

    public static IServiceCollection AddInfrastructureServices(
        this IServiceCollection services, IConfiguration configuration)
    {
        // Database
        services.AddDbContext<AppDbContext>(options =>
            options.UseSqlServer(configuration.GetConnectionString("Default")));

        // Repositories
        services.AddScoped<IProductRepository, ProductRepository>();
        services.AddScoped<IOrderRepository, OrderRepository>();
        services.AddScoped(typeof(IGenericRepository<>), typeof(GenericRepository<>));

        // External services
        services.AddScoped<IEmailService, SmtpEmailService>();
        services.AddHttpClient<IPaymentGateway, StripePaymentGateway>();

        return services;
    }

    public static IServiceCollection AddAuthServices(
        this IServiceCollection services, IConfiguration configuration)
    {
        services.AddScoped<ITokenService, JwtTokenService>();
        services.AddScoped<IPasswordHasher, BCryptPasswordHasher>();

        services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
            .AddJwtBearer(options =>
            {
                options.TokenValidationParameters = new TokenValidationParameters
                {
                    ValidateIssuer = true,
                    ValidIssuer = configuration["Jwt:Issuer"],
                    ValidateAudience = true,
                    ValidAudience = configuration["Jwt:Audience"],
                    ValidateIssuerSigningKey = true,
                    IssuerSigningKey = new SymmetricSecurityKey(
                        Encoding.UTF8.GetBytes(configuration["Jwt:Key"]!))
                };
            });

        return services;
    }
}
```

```csharp
// Program.cs — clean and organized
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddApplicationServices();
builder.Services.AddInfrastructureServices(builder.Configuration);
builder.Services.AddAuthServices(builder.Configuration);
builder.Services.AddControllers();

var app = builder.Build();
```

---

## Module/Installer Pattern

For larger projects, use a discoverable registration interface:

```csharp
// Define a registration interface
public interface IServiceInstaller
{
    void Install(IServiceCollection services, IConfiguration configuration);
}

// Each module implements the interface
public class DatabaseInstaller : IServiceInstaller
{
    public void Install(IServiceCollection services, IConfiguration configuration)
    {
        services.AddDbContext<AppDbContext>(options =>
            options.UseSqlServer(configuration.GetConnectionString("Default")));

        services.AddScoped(typeof(IGenericRepository<>), typeof(GenericRepository<>));
    }
}

public class ApplicationInstaller : IServiceInstaller
{
    public void Install(IServiceCollection services, IConfiguration configuration)
    {
        services.AddScoped<IProductService, ProductService>();
        services.AddScoped<IOrderService, OrderService>();
        services.AddScoped<IUserService, UserService>();
    }
}

public class CachingInstaller : IServiceInstaller
{
    public void Install(IServiceCollection services, IConfiguration configuration)
    {
        services.AddStackExchangeRedisCache(options =>
        {
            options.Configuration = configuration.GetConnectionString("Redis");
        });

        services.AddScoped<ICacheService, RedisCacheService>();
    }
}
```

```csharp
// Auto-discover and run all installers
public static class InstallerExtensions
{
    public static IServiceCollection InstallServicesFromAssembly(
        this IServiceCollection services,
        IConfiguration configuration,
        params Assembly[] assemblies)
    {
        var installers = assemblies
            .SelectMany(a => a.GetTypes())
            .Where(t => typeof(IServiceInstaller).IsAssignableFrom(t)
                     && t is { IsInterface: false, IsAbstract: false })
            .Select(Activator.CreateInstance)
            .Cast<IServiceInstaller>();

        foreach (var installer in installers)
            installer.Install(services, configuration);

        return services;
    }
}

// Program.cs — one line
builder.Services.InstallServicesFromAssembly(
    builder.Configuration,
    typeof(Program).Assembly);
```

---

## Assembly Scanning (Scrutor)

Use the **Scrutor** library to auto-register services by convention:

```bash
dotnet add package Scrutor
```

```csharp
// Register all services matching a naming convention
builder.Services.Scan(scan => scan
    .FromAssemblyOf<Program>()

    // Register all classes ending in "Service"
    .AddClasses(classes => classes.Where(t => t.Name.EndsWith("Service")))
    .AsImplementedInterfaces()
    .WithScopedLifetime()

    // Register all classes ending in "Repository"
    .AddClasses(classes => classes.Where(t => t.Name.EndsWith("Repository")))
    .AsImplementedInterfaces()
    .WithScopedLifetime()

    // Register all validators
    .AddClasses(classes => classes.AssignableTo(typeof(IValidator<>)))
    .AsImplementedInterfaces()
    .WithTransientLifetime()
);
```

### Scrutor Matching Strategies

```csharp
builder.Services.Scan(scan => scan
    .FromAssemblyOf<Program>()

    // Match by interface name → IProductService : ProductService
    .AddClasses(classes => classes.InNamespaceOf<ProductService>())
    .AsMatchingInterface()          // IFoo → Foo
    .WithScopedLifetime()

    // Match specific base class
    .AddClasses(classes => classes.AssignableTo<BaseValidator>())
    .AsSelf()                       // Register as concrete type
    .WithTransientLifetime()

    // Exclude specific classes
    .AddClasses(classes => classes
        .Where(t => t.Name.EndsWith("Handler"))
        .Where(t => !t.Name.StartsWith("Legacy")))
    .AsImplementedInterfaces()
    .WithScopedLifetime()
);
```

---

## Open Generics Registration

Register generic interfaces with their implementations:

```csharp
// Generic interface
public interface IRepository<T> where T : class
{
    Task<T?> GetByIdAsync(int id);
    Task<List<T>> GetAllAsync();
    Task AddAsync(T entity);
    void Update(T entity);
    void Delete(T entity);
}

// Generic implementation
public class Repository<T> : IRepository<T> where T : class
{
    private readonly AppDbContext _context;
    private readonly DbSet<T> _dbSet;

    public Repository(AppDbContext context)
    {
        _context = context;
        _dbSet = context.Set<T>();
    }

    public async Task<T?> GetByIdAsync(int id) => await _dbSet.FindAsync(id);
    public async Task<List<T>> GetAllAsync() => await _dbSet.ToListAsync();
    public async Task AddAsync(T entity) => await _dbSet.AddAsync(entity);
    public void Update(T entity) => _dbSet.Update(entity);
    public void Delete(T entity) => _dbSet.Remove(entity);
}

// Register once — works for ALL entity types
builder.Services.AddScoped(typeof(IRepository<>), typeof(Repository<>));

// Now you can inject:
// IRepository<Product> → Repository<Product>
// IRepository<Order>   → Repository<Order>
// IRepository<User>    → Repository<User>
```

---

## Decorator Pattern Registration

Wrap existing services with additional behavior:

```csharp
// Base service
public interface IProductService
{
    Task<ProductDto?> GetByIdAsync(int id);
}

public class ProductService : IProductService
{
    private readonly AppDbContext _context;
    public ProductService(AppDbContext context) => _context = context;

    public async Task<ProductDto?> GetByIdAsync(int id)
    {
        return await _context.Products
            .Where(p => p.Id == id)
            .Select(p => new ProductDto(p.Id, p.Name, p.Price))
            .FirstOrDefaultAsync();
    }
}

// Decorator: adds caching
public class CachedProductService : IProductService
{
    private readonly IProductService _inner;
    private readonly IMemoryCache _cache;

    public CachedProductService(IProductService inner, IMemoryCache cache)
    {
        _inner = inner;
        _cache = cache;
    }

    public async Task<ProductDto?> GetByIdAsync(int id)
    {
        return await _cache.GetOrCreateAsync($"product-{id}", async entry =>
        {
            entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5);
            return await _inner.GetByIdAsync(id);
        });
    }
}

// Manual decorator registration
builder.Services.AddScoped<ProductService>();
builder.Services.AddScoped<IProductService>(sp =>
{
    var inner = sp.GetRequiredService<ProductService>();
    var cache = sp.GetRequiredService<IMemoryCache>();
    return new CachedProductService(inner, cache);
});

// With Scrutor (cleaner)
builder.Services.AddScoped<IProductService, ProductService>();
builder.Services.Decorate<IProductService, CachedProductService>();
```

---

## Conditional Registration

Register services based on configuration or environment:

```csharp
// Based on configuration
if (builder.Configuration.GetValue<bool>("UseRedis"))
{
    builder.Services.AddScoped<ICacheService, RedisCacheService>();
}
else
{
    builder.Services.AddScoped<ICacheService, InMemoryCacheService>();
}

// Based on environment
if (builder.Environment.IsDevelopment())
{
    builder.Services.AddScoped<IEmailService, ConsoleEmailService>();    // Log to console
}
else
{
    builder.Services.AddScoped<IEmailService, SmtpEmailService>();       // Real email
}

// TryAdd — only registers if not already registered
builder.Services.TryAddScoped<IProductService, ProductService>();
// If IProductService is already registered, this is a no-op

// TryAddEnumerable — prevents duplicate registrations
builder.Services.TryAddEnumerable(
    ServiceDescriptor.Scoped<IValidator, ProductValidator>());
```

---

## Multiple Implementations

Register and resolve multiple implementations of the same interface:

```csharp
public interface INotificationSender
{
    Task SendAsync(string userId, string message);
}

public class EmailNotificationSender : INotificationSender { /* ... */ }
public class SmsNotificationSender : INotificationSender { /* ... */ }
public class PushNotificationSender : INotificationSender { /* ... */ }

// Register all implementations
builder.Services.AddScoped<INotificationSender, EmailNotificationSender>();
builder.Services.AddScoped<INotificationSender, SmsNotificationSender>();
builder.Services.AddScoped<INotificationSender, PushNotificationSender>();

// Inject ALL implementations
public class NotificationService
{
    private readonly IEnumerable<INotificationSender> _senders;

    public NotificationService(IEnumerable<INotificationSender> senders)
        => _senders = senders;

    public async Task NotifyAllChannelsAsync(string userId, string message)
    {
        foreach (var sender in _senders)
            await sender.SendAsync(userId, message);
    }
}
```

---

## Summary

| Pattern                  | When to Use                                    |
|-------------------------|------------------------------------------------|
| Extension methods        | Standard approach, group by feature area       |
| Module/Installer         | Large projects with many service groups        |
| Scrutor scanning         | Convention-based auto-registration             |
| Open generics            | Generic interfaces like `IRepository<T>`       |
| Decorator                | Add cross-cutting concerns (caching, logging)  |
| Conditional              | Environment/config-specific implementations    |
| Multiple implementations | Strategy pattern, fan-out notifications        |
| TryAdd                   | Library code, prevent duplicate registration   |
