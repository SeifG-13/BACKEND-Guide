# Design Patterns & Architecture — Quick Revision Cheat Sheet

## Repository Pattern
```csharp
public interface IRepository<T> where T : BaseEntity {
    Task<T?> GetByIdAsync(int id);
    Task<IReadOnlyList<T>> GetAllAsync();
    Task AddAsync(T entity);
    void Update(T entity);
    void Delete(T entity);
}
// Abstracts data access — swap EF Core for Dapper without changing business logic
```

## Unit of Work
```csharp
public interface IUnitOfWork : IDisposable {
    IProductRepository Products { get; }
    IOrderRepository Orders { get; }
    Task<int> SaveChangesAsync();                 // Single transaction across repos
}
// DbContext IS a Unit of Work — this pattern wraps it explicitly
```

## Specification Pattern
```csharp
public class ActiveProductsSpec : Specification<Product> {
    public ActiveProductsSpec() {
        Query.Where(p => p.IsActive).OrderBy(p => p.Name).Take(10);
    }
}
var products = await _repo.ListAsync(new ActiveProductsSpec());
// Encapsulates query logic in reusable, testable objects
```

## CQRS
```
Commands (write) → separate from Queries (read)
Command: CreateOrderCommand → CommandHandler → Database
Query:   GetOrderQuery      → QueryHandler   → Read-optimized model

Benefits: optimize reads/writes independently, different models per side
```

## MediatR
```csharp
// Request + Handler
public record GetProductQuery(int Id) : IRequest<ProductDto>;
public class GetProductHandler : IRequestHandler<GetProductQuery, ProductDto> {
    public async Task<ProductDto> Handle(GetProductQuery q, CancellationToken ct) { }
}
// Send: var result = await _mediator.Send(new GetProductQuery(5));

// Notification (publish to many)
public record OrderCreated(int OrderId) : INotification;
// Pipeline behaviors: logging, validation, transactions (cross-cutting)
```

## Architecture Patterns

```
Clean Architecture (Onion):
  Domain (center)    → Entities, Value Objects, Interfaces
  Application        → Use Cases, DTOs, MediatR Handlers
  Infrastructure     → EF Core, External Services, Repos
  Presentation       → Controllers, API

  Dependency Rule: inner layers NEVER depend on outer layers

Vertical Slice:
  Feature/              → Each feature has its own folder
    CreateProduct/
      Command.cs        → Request model
      Handler.cs        → Business logic
      Validator.cs      → Validation
      Endpoint.cs       → API endpoint
  → Organized by feature, not by layer
```

## DDD (Domain-Driven Design)
```
Entity         → Has unique identity (Order, User)
Value Object   → No identity, defined by values (Money, Address)
Aggregate      → Cluster of entities with a root (Order → OrderItems)
Aggregate Root → Entry point to the aggregate (only root is accessed externally)
Domain Event   → Something that happened (OrderPlaced, PaymentReceived)
Repository     → Persistence abstraction per aggregate root
```

## When to Use What
```
Small/Simple API      → Controller + Service + DbContext
Medium API            → Clean Architecture + Repository + MediatR
Complex Domain        → DDD + CQRS + Vertical Slices
Microservices         → Vertical Slices or Clean Architecture per service
```
