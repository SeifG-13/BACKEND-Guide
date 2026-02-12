# Onion Architecture

## What Is Onion Architecture?

Onion Architecture is similar to Clean Architecture — it organizes code into **concentric layers** with the domain at the center. The key rule: **dependencies always point inward**.

The name comes from its visual representation — layers wrapping around a core like an onion.

```
            ┌─────────────────────────────────────────┐
            │         Infrastructure / UI              │
            │  (EF Core, APIs, Controllers, Email)     │
            │  ┌─────────────────────────────────────┐│
            │  │        Application Services          ││
            │  │  (Use Cases, Orchestration)           ││
            │  │  ┌─────────────────────────────────┐││
            │  │  │      Domain Services             │││
            │  │  │  (Business Rules, Validation)    │││
            │  │  │  ┌─────────────────────────────┐│││
            │  │  │  │      Domain Model            ││││
            │  │  │  │  (Entities, Value Objects)   ││││
            │  │  │  └─────────────────────────────┘│││
            │  │  └─────────────────────────────────┘││
            │  └─────────────────────────────────────┘│
            └─────────────────────────────────────────┘
```

---

## Onion Architecture Layers

### Layer 1: Domain Model (Core)

The absolute center. Pure entities, value objects, enums. No dependencies.

```csharp
// Entities
public class Product
{
    public int Id { get; private set; }
    public string Name { get; private set; } = string.Empty;
    public Money Price { get; private set; }
    public bool IsActive { get; private set; } = true;

    public void UpdatePrice(Money newPrice)
    {
        if (newPrice.Amount <= 0)
            throw new DomainException("Price must be positive");
        Price = newPrice;
    }

    public void Deactivate() => IsActive = false;
}

// Value Objects
public record Money(decimal Amount, string Currency)
{
    public static Money USD(decimal amount) => new(amount, "USD");
    public Money Add(Money other)
    {
        if (Currency != other.Currency)
            throw new DomainException("Cannot add different currencies");
        return new Money(Amount + other.Amount, Currency);
    }
}
```

### Layer 2: Domain Services

Business logic that doesn't belong to a single entity:

```csharp
// Interface defined in domain
public interface IPricingService
{
    Money CalculateDiscount(Product product, Customer customer);
}

public interface IProductRepository
{
    Task<Product?> GetByIdAsync(int id);
    Task<IEnumerable<Product>> GetByCategoryAsync(int categoryId);
    Task AddAsync(Product product);
    void Update(Product product);
}
```

### Layer 3: Application Services

Use cases, orchestration, DTOs. References domain layers.

```csharp
public interface IProductAppService
{
    Task<ProductDto> CreateAsync(CreateProductRequest request);
    Task<ProductDto?> GetByIdAsync(int id);
    Task UpdatePriceAsync(int id, decimal newPrice);
}

public class ProductAppService : IProductAppService
{
    private readonly IProductRepository _repo;
    private readonly IUnitOfWork _unitOfWork;

    public ProductAppService(IProductRepository repo, IUnitOfWork unitOfWork)
    {
        _repo = repo;
        _unitOfWork = unitOfWork;
    }

    public async Task<ProductDto> CreateAsync(CreateProductRequest request)
    {
        var product = new Product(request.Name, Money.USD(request.Price));
        await _repo.AddAsync(product);
        await _unitOfWork.SaveChangesAsync();
        return product.ToDto();
    }

    public async Task UpdatePriceAsync(int id, decimal newPrice)
    {
        var product = await _repo.GetByIdAsync(id)
            ?? throw new NotFoundException("Product not found");

        product.UpdatePrice(Money.USD(newPrice)); // Domain logic
        _repo.Update(product);
        await _unitOfWork.SaveChangesAsync();
    }
}
```

### Layer 4: Infrastructure / UI (Outermost)

Implements interfaces, provides concrete database/service implementations:

```csharp
// Repository implementation
public class ProductRepository : IProductRepository
{
    private readonly AppDbContext _context;
    public ProductRepository(AppDbContext context) => _context = context;

    public async Task<Product?> GetByIdAsync(int id)
        => await _context.Products.FindAsync(id);

    public async Task<IEnumerable<Product>> GetByCategoryAsync(int categoryId)
        => await _context.Products.Where(p => p.CategoryId == categoryId).ToListAsync();

    public async Task AddAsync(Product product)
        => await _context.Products.AddAsync(product);

    public void Update(Product product)
        => _context.Products.Update(product);
}
```

---

## Onion vs Clean Architecture

| Aspect              | Onion Architecture         | Clean Architecture            |
|--------------------|----------------------------|-------------------------------|
| Core concept        | Same (dependencies inward) | Same (dependencies inward)    |
| Layer names         | Domain Model → Domain Services → App Services → Infrastructure | Domain → Application → Infrastructure → Presentation |
| Origin              | Jeffrey Palermo (2008)     | Robert C. Martin (2012)       |
| Focus               | Domain model purity        | Use case driven               |
| In practice         | Very similar               | Very similar                  |

The differences are mostly in naming and emphasis. Both enforce the same dependency rule.

---

## Project Structure

```
Solution/
├── MyApp.Domain/                 ← Layers 1 & 2
│   ├── Entities/
│   ├── ValueObjects/
│   ├── Interfaces/               ← Repository & service interfaces
│   ├── Services/                 ← Domain services
│   ├── Exceptions/
│   └── Enums/
│
├── MyApp.Application/            ← Layer 3
│   ├── DTOs/
│   ├── Interfaces/               ← App service interfaces
│   ├── Services/                 ← App service implementations
│   └── Mappings/
│
├── MyApp.Infrastructure/         ← Layer 4 (data)
│   ├── Data/
│   │   ├── AppDbContext.cs
│   │   ├── Repositories/
│   │   └── Configurations/
│   └── ExternalServices/
│
└── MyApp.API/                    ← Layer 4 (presentation)
    ├── Controllers/
    ├── Middleware/
    └── Program.cs
```

---

## Key Principles

1. **The Domain Model is the center** — it has zero external dependencies
2. **Interfaces in inner layers, implementations in outer layers** — Dependency Inversion
3. **Outer layers can depend on inner layers** — never the reverse
4. **Infrastructure is a detail** — the database, file system, email are all implementation details
5. **Testability** — inner layers are easily unit tested without external dependencies

---

## Summary

| Layer                | Contains                              | Depends On          |
|---------------------|---------------------------------------|---------------------|
| Domain Model         | Entities, Value Objects, Enums       | Nothing             |
| Domain Services      | Interfaces, business rules           | Domain Model        |
| Application Services | Use cases, DTOs, orchestration       | Domain layers       |
| Infrastructure       | EF Core, repos, external services    | All inner layers    |
| UI / API             | Controllers, middleware              | Application layer   |
