# Unit of Work Pattern

## What Is Unit of Work?

Unit of Work is a pattern that groups **multiple database operations into a single transaction**. Either all changes succeed together, or none of them are saved.

```
Without Unit of Work:
  _productRepo.SaveChanges();   ← Saves products
  _orderRepo.SaveChanges();     ← Saves orders (separate transaction)
  // If orders fail, products are already saved — inconsistent state!

With Unit of Work:
  _productRepo.Add(product);
  _orderRepo.Add(order);
  _unitOfWork.SaveChanges();    ← One transaction for everything
  // If anything fails, nothing is saved — consistent state!
```

---

## How Repository + Unit of Work Work Together

```
┌─────────────────────────────────────────────────┐
│                 Unit of Work                     │
│                                                  │
│  ┌──────────────┐  ┌──────────────┐             │
│  │ Product Repo  │  │  Order Repo  │  ...        │
│  └──────┬───────┘  └──────┬───────┘             │
│         │                  │                     │
│         └────────┬─────────┘                     │
│                  │                               │
│            DbContext                             │
│         (shared instance)                        │
│                  │                               │
│         SaveChangesAsync()                       │
│      (single transaction)                        │
└─────────────────────────────────────────────────┘
```

---

## Implementation

### Interface

```csharp
public interface IUnitOfWork : IDisposable
{
    IProductRepository Products { get; }
    IOrderRepository Orders { get; }
    IUserRepository Users { get; }
    ICategoryRepository Categories { get; }

    Task<int> SaveChangesAsync(CancellationToken cancellationToken = default);
}
```

### Implementation

```csharp
public class UnitOfWork : IUnitOfWork
{
    private readonly AppDbContext _context;

    public UnitOfWork(AppDbContext context)
    {
        _context = context;
    }

    // Lazy initialization — repositories are created only when accessed
    private IProductRepository? _products;
    private IOrderRepository? _orders;
    private IUserRepository? _users;
    private ICategoryRepository? _categories;

    public IProductRepository Products =>
        _products ??= new ProductRepository(_context);

    public IOrderRepository Orders =>
        _orders ??= new OrderRepository(_context);

    public IUserRepository Users =>
        _users ??= new UserRepository(_context);

    public ICategoryRepository Categories =>
        _categories ??= new CategoryRepository(_context);

    public async Task<int> SaveChangesAsync(CancellationToken cancellationToken = default)
    {
        return await _context.SaveChangesAsync(cancellationToken);
    }

    public void Dispose()
    {
        _context.Dispose();
    }
}
```

### Registration

```csharp
builder.Services.AddScoped<IUnitOfWork, UnitOfWork>();
```

---

## Usage in Services

### Single Entity Operation

```csharp
public class ProductService : IProductService
{
    private readonly IUnitOfWork _unitOfWork;

    public ProductService(IUnitOfWork unitOfWork)
    {
        _unitOfWork = unitOfWork;
    }

    public async Task<ProductDto> CreateAsync(CreateProductRequest request)
    {
        // Verify category exists
        var categoryExists = await _unitOfWork.Categories.ExistsAsync(request.CategoryId);
        if (!categoryExists)
            throw new NotFoundException("Category not found");

        var product = new Product
        {
            Name = request.Name,
            Price = request.Price,
            CategoryId = request.CategoryId
        };

        await _unitOfWork.Products.AddAsync(product);
        await _unitOfWork.SaveChangesAsync();  // One save for everything

        return product.ToDto();
    }
}
```

### Multi-Entity Transaction

```csharp
public class OrderService : IOrderService
{
    private readonly IUnitOfWork _unitOfWork;

    public OrderService(IUnitOfWork unitOfWork)
    {
        _unitOfWork = unitOfWork;
    }

    public async Task<OrderDto> PlaceOrderAsync(int userId, PlaceOrderRequest request)
    {
        // 1. Validate user
        var user = await _unitOfWork.Users.GetByIdAsync(userId)
            ?? throw new NotFoundException("User not found");

        // 2. Create order
        var order = new Order
        {
            UserId = userId,
            Status = OrderStatus.Pending
        };

        // 3. Add items and calculate total
        decimal total = 0;
        foreach (var item in request.Items)
        {
            var product = await _unitOfWork.Products.GetByIdAsync(item.ProductId)
                ?? throw new NotFoundException($"Product {item.ProductId} not found");

            order.Items.Add(new OrderItem
            {
                ProductId = product.Id,
                Quantity = item.Quantity,
                Price = product.Price
            });

            total += product.Price * item.Quantity;
        }
        order.Total = total;

        // 4. Save everything in ONE transaction
        await _unitOfWork.Orders.AddAsync(order);
        await _unitOfWork.SaveChangesAsync();
        // If ANY part fails, NOTHING is saved

        return order.ToDto();
    }
}
```

---

## Generic Unit of Work (Alternative)

Instead of listing every repository, resolve them dynamically:

```csharp
public interface IUnitOfWork : IDisposable
{
    IRepository<T> Repository<T>() where T : BaseEntity;
    Task<int> SaveChangesAsync(CancellationToken cancellationToken = default);
}

public class UnitOfWork : IUnitOfWork
{
    private readonly AppDbContext _context;
    private readonly Dictionary<Type, object> _repositories = new();

    public UnitOfWork(AppDbContext context) => _context = context;

    public IRepository<T> Repository<T>() where T : BaseEntity
    {
        var type = typeof(T);
        if (!_repositories.ContainsKey(type))
        {
            _repositories[type] = new Repository<T>(_context);
        }
        return (IRepository<T>)_repositories[type];
    }

    public async Task<int> SaveChangesAsync(CancellationToken cancellationToken = default)
        => await _context.SaveChangesAsync(cancellationToken);

    public void Dispose() => _context.Dispose();
}

// Usage
var product = await _unitOfWork.Repository<Product>().GetByIdAsync(1);
await _unitOfWork.Repository<Order>().AddAsync(order);
await _unitOfWork.SaveChangesAsync();
```

---

## With Explicit Transactions

For complex scenarios needing explicit transaction control:

```csharp
public interface IUnitOfWork : IDisposable
{
    // ... repositories and SaveChanges

    Task BeginTransactionAsync();
    Task CommitTransactionAsync();
    Task RollbackTransactionAsync();
}

public class UnitOfWork : IUnitOfWork
{
    private readonly AppDbContext _context;
    private IDbContextTransaction? _transaction;

    public async Task BeginTransactionAsync()
    {
        _transaction = await _context.Database.BeginTransactionAsync();
    }

    public async Task CommitTransactionAsync()
    {
        await _context.SaveChangesAsync();
        if (_transaction is not null)
            await _transaction.CommitAsync();
    }

    public async Task RollbackTransactionAsync()
    {
        if (_transaction is not null)
            await _transaction.RollbackAsync();
    }

    public void Dispose()
    {
        _transaction?.Dispose();
        _context.Dispose();
    }
}

// Usage
await _unitOfWork.BeginTransactionAsync();
try
{
    await _unitOfWork.Products.AddAsync(product);
    await _unitOfWork.Orders.AddAsync(order);
    await _unitOfWork.CommitTransactionAsync();
}
catch
{
    await _unitOfWork.RollbackTransactionAsync();
    throw;
}
```

---

## Summary

| Concept              | Description                                           |
|---------------------|-------------------------------------------------------|
| Unit of Work         | Groups operations into a single transaction           |
| `SaveChangesAsync()` | Single save point for all repositories               |
| Shared DbContext     | All repositories use the same context instance        |
| Lazy initialization  | Repositories created on first access                  |
| Transaction          | All succeed or all fail — data consistency            |
| Registration         | `AddScoped<IUnitOfWork, UnitOfWork>()`               |
