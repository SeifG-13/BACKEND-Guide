# Clean Architecture

## What Is Clean Architecture?

Clean Architecture organizes code into **concentric layers** where dependencies point **inward**. The inner layers define business rules, and the outer layers handle infrastructure concerns.

```
┌──────────────────────────────────────────────────────────────┐
│  PRESENTATION (Controllers, Minimal APIs)                     │
│  ┌──────────────────────────────────────────────────────────┐│
│  │  INFRASTRUCTURE (EF Core, External Services, Email)       ││
│  │  ┌──────────────────────────────────────────────────────┐││
│  │  │  APPLICATION (Use Cases, DTOs, Interfaces)            │││
│  │  │  ┌──────────────────────────────────────────────────┐│││
│  │  │  │  DOMAIN (Entities, Value Objects, Business Rules) ││││
│  │  │  └──────────────────────────────────────────────────┘│││
│  │  └──────────────────────────────────────────────────────┘││
│  └──────────────────────────────────────────────────────────┘│
└──────────────────────────────────────────────────────────────┘

Dependencies flow INWARD →
Domain knows NOTHING about outer layers
```

### The Dependency Rule

> **Inner layers NEVER depend on outer layers.**

- Domain does NOT reference Application, Infrastructure, or Presentation
- Application does NOT reference Infrastructure or Presentation
- Infrastructure references Application (to implement interfaces)
- Presentation references Application (to call use cases)

---

## Project Structure

```
Solution/
├── src/
│   ├── MyApp.Domain/                 ← Core business logic (innermost)
│   │   ├── Entities/
│   │   ├── ValueObjects/
│   │   ├── Enums/
│   │   ├── Exceptions/
│   │   └── Interfaces/               ← Repository interfaces (defined here)
│   │
│   ├── MyApp.Application/            ← Use cases, DTOs, orchestration
│   │   ├── DTOs/
│   │   ├── Interfaces/               ← Service interfaces
│   │   ├── Services/                 ← Business logic implementations
│   │   ├── Mappings/
│   │   └── Validators/
│   │
│   ├── MyApp.Infrastructure/         ← External concerns
│   │   ├── Data/
│   │   │   ├── AppDbContext.cs
│   │   │   ├── Repositories/
│   │   │   └── Configurations/
│   │   ├── Services/                 ← Email, file storage, etc.
│   │   └── DependencyInjection.cs
│   │
│   └── MyApp.API/                    ← Entry point, controllers
│       ├── Controllers/
│       ├── Middleware/
│       ├── Program.cs
│       └── appsettings.json
│
└── tests/
    ├── MyApp.Domain.Tests/
    ├── MyApp.Application.Tests/
    └── MyApp.API.Tests/
```

### Project References

```
MyApp.API           → references → MyApp.Application, MyApp.Infrastructure
MyApp.Infrastructure → references → MyApp.Application, MyApp.Domain
MyApp.Application   → references → MyApp.Domain
MyApp.Domain        → references → NOTHING (zero dependencies)
```

---

## Layer by Layer

### Domain Layer (Innermost)

Pure business logic. No frameworks, no NuGet packages, no EF Core.

```csharp
// Entities
public class Order : BaseEntity
{
    public decimal Total { get; private set; }
    public OrderStatus Status { get; private set; } = OrderStatus.Pending;
    public int CustomerId { get; private set; }

    private readonly List<OrderItem> _items = new();
    public IReadOnlyCollection<OrderItem> Items => _items.AsReadOnly();

    public void AddItem(int productId, decimal price, int quantity)
    {
        if (quantity <= 0)
            throw new DomainException("Quantity must be positive");

        _items.Add(new OrderItem(productId, price, quantity));
        RecalculateTotal();
    }

    public void Cancel()
    {
        if (Status == OrderStatus.Shipped)
            throw new DomainException("Cannot cancel a shipped order");
        Status = OrderStatus.Cancelled;
    }

    private void RecalculateTotal() => Total = _items.Sum(i => i.Subtotal);
}

// Interfaces (defined in Domain, implemented in Infrastructure)
public interface IOrderRepository
{
    Task<Order?> GetByIdAsync(int id);
    Task<IEnumerable<Order>> GetByCustomerAsync(int customerId);
    Task<Order> AddAsync(Order order);
    void Update(Order order);
}

// Domain exceptions
public class DomainException : Exception
{
    public DomainException(string message) : base(message) { }
}
```

### Application Layer

Use cases, DTOs, service interfaces. References Domain only.

```csharp
// DTOs
public record CreateOrderRequest(int CustomerId, List<OrderItemRequest> Items);
public record OrderItemRequest(int ProductId, int Quantity);
public record OrderResponse(int Id, decimal Total, string Status, List<OrderItemResponse> Items);

// Service interface
public interface IOrderService
{
    Task<OrderResponse> CreateOrderAsync(CreateOrderRequest request);
    Task<OrderResponse?> GetByIdAsync(int id);
    Task CancelOrderAsync(int id);
}

// Service implementation
public class OrderService : IOrderService
{
    private readonly IOrderRepository _orderRepo;
    private readonly IProductRepository _productRepo;
    private readonly IUnitOfWork _unitOfWork;

    public OrderService(
        IOrderRepository orderRepo,
        IProductRepository productRepo,
        IUnitOfWork unitOfWork)
    {
        _orderRepo = orderRepo;
        _productRepo = productRepo;
        _unitOfWork = unitOfWork;
    }

    public async Task<OrderResponse> CreateOrderAsync(CreateOrderRequest request)
    {
        var order = new Order { CustomerId = request.CustomerId };

        foreach (var item in request.Items)
        {
            var product = await _productRepo.GetByIdAsync(item.ProductId)
                ?? throw new NotFoundException($"Product {item.ProductId} not found");

            order.AddItem(product.Id, product.Price, item.Quantity);
        }

        await _orderRepo.AddAsync(order);
        await _unitOfWork.SaveChangesAsync();

        return order.ToResponse();
    }
}
```

### Infrastructure Layer

Implements interfaces defined in Domain/Application. References both.

```csharp
// Repository implementation (implements Domain interface)
public class OrderRepository : Repository<Order>, IOrderRepository
{
    public OrderRepository(AppDbContext context) : base(context) { }

    public async Task<IEnumerable<Order>> GetByCustomerAsync(int customerId)
    {
        return await _dbSet
            .Include(o => o.Items)
            .Where(o => o.CustomerId == customerId)
            .OrderByDescending(o => o.CreatedAt)
            .ToListAsync();
    }
}

// DI registration for infrastructure services
public static class DependencyInjection
{
    public static IServiceCollection AddInfrastructure(
        this IServiceCollection services, IConfiguration config)
    {
        services.AddDbContext<AppDbContext>(options =>
            options.UseSqlServer(config.GetConnectionString("DefaultConnection")));

        services.AddScoped<IUnitOfWork, UnitOfWork>();
        services.AddScoped<IOrderRepository, OrderRepository>();
        services.AddScoped<IProductRepository, ProductRepository>();

        return services;
    }
}
```

### Presentation Layer (API)

Controllers, middleware, Program.cs. References Application and Infrastructure.

```csharp
// Program.cs
builder.Services.AddApplication();      // Register Application services
builder.Services.AddInfrastructure(builder.Configuration); // Register Infrastructure

// Controller
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly IOrderService _orderService;

    public OrdersController(IOrderService orderService) => _orderService = orderService;

    [HttpPost]
    public async Task<IActionResult> Create(CreateOrderRequest request)
    {
        var order = await _orderService.CreateOrderAsync(request);
        return CreatedAtAction(nameof(GetById), new { id = order.Id }, order);
    }

    [HttpGet("{id}")]
    public async Task<IActionResult> GetById(int id)
    {
        var order = await _orderService.GetByIdAsync(id);
        return order is not null ? Ok(order) : NotFound();
    }
}
```

---

## Benefits

| Benefit                  | Description                                        |
|-------------------------|----------------------------------------------------|
| Framework independence   | Domain doesn't depend on EF Core or ASP.NET       |
| Testability             | Business logic can be tested without database       |
| Flexibility             | Swap database, UI framework, or external services   |
| Maintainability         | Clear boundaries make changes predictable           |
| Separation of concerns  | Each layer has a single responsibility              |

---

## Summary

| Layer           | Contains                        | References            |
|----------------|----------------------------------|-----------------------|
| **Domain**      | Entities, interfaces, rules     | Nothing               |
| **Application** | Use cases, DTOs, services       | Domain                |
| **Infrastructure** | EF Core, repos, external APIs | Domain, Application   |
| **Presentation** | Controllers, middleware         | Application, Infra    |
