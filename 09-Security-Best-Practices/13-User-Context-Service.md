# User Context Service

## What Is a User Context Service?

A user context service provides a **clean, centralized way to access the current authenticated user's information** (ID, email, roles) throughout your application. Instead of manually extracting claims from `HttpContext.User` in every controller or service, you inject a single service.

```
Without User Context Service:
  Controller → HttpContext.User.FindFirst(ClaimTypes.NameIdentifier)?.Value
  Service    → How do I get the user ID here? Pass it as parameter? Inject HttpContext?

With User Context Service:
  Controller → _userContext.UserId
  Service    → _userContext.UserId
  Repository → _userContext.UserId
  Anywhere   → _userContext.UserId
```

---

## The Problem

Accessing the current user is messy without a dedicated service:

```csharp
// Every controller repeats this
[Authorize]
[HttpPost]
public async Task<IActionResult> Create(ProductDto dto)
{
    var userId = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
    var email = User.FindFirst(ClaimTypes.Email)?.Value;
    var role = User.FindFirst(ClaimTypes.Role)?.Value;
    var isAdmin = User.IsInRole("Admin");

    // Now pass userId to every service method...
    await _productService.CreateAsync(dto, userId!);
    return Ok();
}

// Services need userId as a parameter — ugly
public async Task CreateAsync(ProductDto dto, string userId)
{
    var product = new Product
    {
        Name = dto.Name,
        CreatedByUserId = userId   // Passed from controller
    };
}
```

---

## User Context Service Implementation

### Interface

```csharp
public interface IUserContext
{
    string UserId { get; }
    string Email { get; }
    string FullName { get; }
    IEnumerable<string> Roles { get; }
    bool IsAuthenticated { get; }
    bool IsInRole(string role);
}
```

### Implementation

```csharp
public class UserContext : IUserContext
{
    private readonly IHttpContextAccessor _httpContextAccessor;

    public UserContext(IHttpContextAccessor httpContextAccessor)
        => _httpContextAccessor = httpContextAccessor;

    private ClaimsPrincipal? User => _httpContextAccessor.HttpContext?.User;

    public string UserId =>
        User?.FindFirst(ClaimTypes.NameIdentifier)?.Value
        ?? throw new UnauthorizedAccessException("User is not authenticated");

    public string Email =>
        User?.FindFirst(ClaimTypes.Email)?.Value ?? string.Empty;

    public string FullName =>
        User?.FindFirst(ClaimTypes.Name)?.Value ?? string.Empty;

    public IEnumerable<string> Roles =>
        User?.FindAll(ClaimTypes.Role).Select(c => c.Value)
        ?? Enumerable.Empty<string>();

    public bool IsAuthenticated =>
        User?.Identity?.IsAuthenticated ?? false;

    public bool IsInRole(string role) =>
        User?.IsInRole(role) ?? false;
}
```

### Registration

```csharp
// Program.cs
builder.Services.AddHttpContextAccessor();              // Required
builder.Services.AddScoped<IUserContext, UserContext>();  // Scoped — per request
```

---

## Usage

### In Controllers

```csharp
[Authorize]
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IProductService _productService;
    private readonly IUserContext _userContext;

    public ProductsController(
        IProductService productService,
        IUserContext userContext)
    {
        _productService = productService;
        _userContext = userContext;
    }

    [HttpPost]
    public async Task<IActionResult> Create(CreateProductDto dto)
    {
        // No need to extract claims manually
        var product = await _productService.CreateAsync(dto);
        return Ok(product);
    }

    [HttpGet("my-products")]
    public async Task<IActionResult> GetMyProducts()
    {
        var userId = _userContext.UserId;  // Clean access
        var products = await _productService.GetByUserAsync(userId);
        return Ok(products);
    }
}
```

### In Services

```csharp
public class ProductService : IProductService
{
    private readonly AppDbContext _context;
    private readonly IUserContext _userContext;

    public ProductService(AppDbContext context, IUserContext userContext)
    {
        _context = context;
        _userContext = userContext;
    }

    public async Task<Product> CreateAsync(CreateProductDto dto)
    {
        var product = new Product
        {
            Name = dto.Name,
            Price = dto.Price,
            CreatedByUserId = _userContext.UserId,     // Direct access
            CreatedByEmail = _userContext.Email
        };

        _context.Products.Add(product);
        await _context.SaveChangesAsync();
        return product;
    }

    public async Task<List<Product>> GetByUserAsync(string userId)
    {
        return await _context.Products
            .Where(p => p.CreatedByUserId == userId)
            .ToListAsync();
    }

    public async Task DeleteAsync(int productId)
    {
        var product = await _context.Products.FindAsync(productId)
            ?? throw new NotFoundException("Product not found");

        // Only owner or admin can delete
        if (product.CreatedByUserId != _userContext.UserId
            && !_userContext.IsInRole("Admin"))
            throw new ForbiddenException("Not authorized to delete this product");

        _context.Products.Remove(product);
        await _context.SaveChangesAsync();
    }
}
```

---

## Auto-Setting Audit Fields

Use the user context service to automatically set `CreatedBy` and `ModifiedBy` fields in `SaveChanges`:

```csharp
public class AppDbContext : DbContext
{
    private readonly IUserContext _userContext;

    public AppDbContext(
        DbContextOptions<AppDbContext> options,
        IUserContext userContext)
        : base(options)
    {
        _userContext = userContext;
    }

    public override async Task<int> SaveChangesAsync(CancellationToken ct = default)
    {
        foreach (var entry in ChangeTracker.Entries<AuditableEntity>())
        {
            switch (entry.State)
            {
                case EntityState.Added:
                    entry.Entity.CreatedAt = DateTime.UtcNow;
                    entry.Entity.CreatedBy = _userContext.IsAuthenticated
                        ? _userContext.UserId : "system";
                    break;

                case EntityState.Modified:
                    entry.Entity.ModifiedAt = DateTime.UtcNow;
                    entry.Entity.ModifiedBy = _userContext.IsAuthenticated
                        ? _userContext.UserId : "system";
                    break;
            }
        }

        return await base.SaveChangesAsync(ct);
    }
}

public abstract class AuditableEntity
{
    public DateTime CreatedAt { get; set; }
    public string CreatedBy { get; set; } = string.Empty;
    public DateTime? ModifiedAt { get; set; }
    public string? ModifiedBy { get; set; }
}
```

---

## Soft Delete with User Context

```csharp
public override async Task<int> SaveChangesAsync(CancellationToken ct = default)
{
    foreach (var entry in ChangeTracker.Entries<ISoftDeletable>())
    {
        if (entry.State == EntityState.Deleted)
        {
            entry.State = EntityState.Modified;
            entry.Entity.IsDeleted = true;
            entry.Entity.DeletedAt = DateTime.UtcNow;
            entry.Entity.DeletedBy = _userContext.IsAuthenticated
                ? _userContext.UserId : "system";
        }
    }

    // ... audit fields logic

    return await base.SaveChangesAsync(ct);
}
```

---

## Using in Global Query Filters

Automatically filter data by the current user:

```csharp
// Only show current user's data (multi-tenant)
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // This won't work directly because OnModelCreating runs once at startup.
    // Instead, use a method that resolves at query time:

    modelBuilder.Entity<Product>().HasQueryFilter(
        p => p.CreatedByUserId == _userContext.UserId);
}
```

> **Warning**: Query filters with injected services can be tricky. The `_userContext.UserId` is evaluated at query time (not model creation time), so this works with scoped DbContext. But test carefully.

---

## Handling Unauthenticated Access

```csharp
public class UserContext : IUserContext
{
    // Option 1: Throw on unauthenticated access
    public string UserId =>
        User?.FindFirst(ClaimTypes.NameIdentifier)?.Value
        ?? throw new UnauthorizedAccessException("User is not authenticated");

    // Option 2: Return null (for optional auth scenarios)
    public string? UserIdOrDefault =>
        User?.FindFirst(ClaimTypes.NameIdentifier)?.Value;
}
```

For services that might run outside HTTP context (background services):

```csharp
public class UserContext : IUserContext
{
    private readonly IHttpContextAccessor _httpContextAccessor;

    public bool IsAuthenticated =>
        _httpContextAccessor.HttpContext?.User?.Identity?.IsAuthenticated ?? false;

    public string UserId =>
        IsAuthenticated
            ? User!.FindFirst(ClaimTypes.NameIdentifier)!.Value
            : "system";  // Fallback for background services
}
```

---

## Custom Claims

Extend the user context with application-specific claims:

```csharp
public interface IUserContext
{
    string UserId { get; }
    string Email { get; }
    string FullName { get; }
    IEnumerable<string> Roles { get; }
    bool IsAuthenticated { get; }
    bool IsInRole(string role);

    // Custom claims
    string? TenantId { get; }
    string? Department { get; }
    IEnumerable<string> Permissions { get; }
}

public class UserContext : IUserContext
{
    // ... standard implementation

    public string? TenantId =>
        User?.FindFirst("TenantId")?.Value;

    public string? Department =>
        User?.FindFirst("Department")?.Value;

    public IEnumerable<string> Permissions =>
        User?.FindAll("Permission").Select(c => c.Value)
        ?? Enumerable.Empty<string>();
}
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| IUserContext                | Interface to access current user info            |
| IHttpContextAccessor       | Provides access to HttpContext outside controllers|
| Scoped registration        | One instance per HTTP request                    |
| ClaimTypes.NameIdentifier  | Standard claim for user ID                       |
| Audit fields               | Auto-set CreatedBy/ModifiedBy in SaveChanges     |
| Soft delete                | Auto-set DeletedBy using user context            |
| Background services        | Fall back to "system" when no HTTP context       |
| Custom claims              | Extend with TenantId, Permissions, etc.          |
