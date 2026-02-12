# Repository Pattern

## What Is the Repository Pattern?

The Repository Pattern abstracts **data access logic** behind a clean interface. Instead of using `DbContext` directly in services/controllers, you go through a repository that hides the database details.

```
Without Repository:
  Controller → Service → DbContext (EF Core) → Database
                         ^^^^^^^^ tightly coupled

With Repository:
  Controller → Service → IRepository → Repository → DbContext → Database
                         ^^^^^^^^^^^^ abstraction layer
```

### Why?

- **Separation of concerns** — business logic doesn't know about EF Core
- **Testability** — mock `IRepository` in unit tests instead of DbContext
- **Single Responsibility** — each repository handles one entity
- **Consistency** — all data access follows the same patterns
- **Swappable** — change from EF Core to Dapper without touching services

---

## Generic Repository Interface

```csharp
public interface IRepository<T> where T : BaseEntity
{
    Task<T?> GetByIdAsync(int id);
    Task<IEnumerable<T>> GetAllAsync();
    Task<T> AddAsync(T entity);
    void Update(T entity);
    void Delete(T entity);
    Task<bool> ExistsAsync(int id);
    Task<int> CountAsync();
}
```

## Generic Repository Implementation

```csharp
public class Repository<T> : IRepository<T> where T : BaseEntity
{
    protected readonly AppDbContext _context;
    protected readonly DbSet<T> _dbSet;

    public Repository(AppDbContext context)
    {
        _context = context;
        _dbSet = context.Set<T>();
    }

    public async Task<T?> GetByIdAsync(int id)
    {
        return await _dbSet.FindAsync(id);
    }

    public async Task<IEnumerable<T>> GetAllAsync()
    {
        return await _dbSet.ToListAsync();
    }

    public async Task<T> AddAsync(T entity)
    {
        await _dbSet.AddAsync(entity);
        return entity;
    }

    public void Update(T entity)
    {
        _dbSet.Update(entity);
    }

    public void Delete(T entity)
    {
        _dbSet.Remove(entity);
    }

    public async Task<bool> ExistsAsync(int id)
    {
        return await _dbSet.AnyAsync(e => e.Id == id);
    }

    public async Task<int> CountAsync()
    {
        return await _dbSet.CountAsync();
    }
}
```

---

## Specific Repository (Extends Generic)

When an entity needs custom queries beyond basic CRUD:

```csharp
// Interface
public interface IProductRepository : IRepository<Product>
{
    Task<IEnumerable<Product>> GetByCategoryAsync(int categoryId);
    Task<IEnumerable<Product>> GetActiveAsync();
    Task<IEnumerable<Product>> SearchAsync(string query);
    Task<Product?> GetWithCategoryAsync(int id);
    Task<IEnumerable<Product>> GetTopSellingAsync(int count);
}

// Implementation
public class ProductRepository : Repository<Product>, IProductRepository
{
    public ProductRepository(AppDbContext context) : base(context) { }

    public async Task<IEnumerable<Product>> GetByCategoryAsync(int categoryId)
    {
        return await _dbSet
            .Where(p => p.CategoryId == categoryId)
            .OrderBy(p => p.Name)
            .ToListAsync();
    }

    public async Task<IEnumerable<Product>> GetActiveAsync()
    {
        return await _dbSet
            .Where(p => p.IsActive)
            .ToListAsync();
    }

    public async Task<IEnumerable<Product>> SearchAsync(string query)
    {
        return await _dbSet
            .Where(p => p.Name.Contains(query) || p.Description!.Contains(query))
            .OrderBy(p => p.Name)
            .ToListAsync();
    }

    public async Task<Product?> GetWithCategoryAsync(int id)
    {
        return await _dbSet
            .Include(p => p.Category)
            .FirstOrDefaultAsync(p => p.Id == id);
    }

    public async Task<IEnumerable<Product>> GetTopSellingAsync(int count)
    {
        return await _dbSet
            .OrderByDescending(p => p.TotalSold)
            .Take(count)
            .ToListAsync();
    }
}
```

---

## Registration

```csharp
// Program.cs
builder.Services.AddScoped(typeof(IRepository<>), typeof(Repository<>));
builder.Services.AddScoped<IProductRepository, ProductRepository>();
builder.Services.AddScoped<IOrderRepository, OrderRepository>();
builder.Services.AddScoped<IUserRepository, UserRepository>();
```

---

## Usage in Services

```csharp
public class ProductService : IProductService
{
    private readonly IProductRepository _productRepo;
    private readonly IUnitOfWork _unitOfWork;

    public ProductService(IProductRepository productRepo, IUnitOfWork unitOfWork)
    {
        _productRepo = productRepo;
        _unitOfWork = unitOfWork;
    }

    public async Task<ProductDto?> GetByIdAsync(int id)
    {
        var product = await _productRepo.GetWithCategoryAsync(id);
        if (product is null) return null;

        return new ProductDto
        {
            Id = product.Id,
            Name = product.Name,
            Price = product.Price,
            Category = product.Category.Name
        };
    }

    public async Task<ProductDto> CreateAsync(CreateProductRequest request)
    {
        var product = new Product
        {
            Name = request.Name,
            Price = request.Price,
            CategoryId = request.CategoryId
        };

        await _productRepo.AddAsync(product);
        await _unitOfWork.SaveChangesAsync();

        return new ProductDto { Id = product.Id, Name = product.Name, Price = product.Price };
    }
}
```

---

## Repository with Pagination

```csharp
public interface IRepository<T> where T : BaseEntity
{
    // ... basic CRUD methods

    Task<PagedResult<T>> GetPagedAsync(
        int page,
        int pageSize,
        Expression<Func<T, bool>>? filter = null,
        Expression<Func<T, object>>? orderBy = null,
        bool descending = false);
}

public async Task<PagedResult<T>> GetPagedAsync(
    int page,
    int pageSize,
    Expression<Func<T, bool>>? filter = null,
    Expression<Func<T, object>>? orderBy = null,
    bool descending = false)
{
    var query = _dbSet.AsQueryable();

    if (filter is not null)
        query = query.Where(filter);

    var totalCount = await query.CountAsync();

    if (orderBy is not null)
        query = descending ? query.OrderByDescending(orderBy) : query.OrderBy(orderBy);

    var items = await query
        .Skip((page - 1) * pageSize)
        .Take(pageSize)
        .ToListAsync();

    return new PagedResult<T>(items, totalCount, page, pageSize);
}
```

---

## Summary

| Concept              | Description                                           |
|---------------------|-------------------------------------------------------|
| `IRepository<T>`     | Generic interface for basic CRUD                     |
| `Repository<T>`      | Generic implementation using DbSet\<T\>              |
| Specific repository   | Extends generic with entity-specific queries         |
| Registration          | `AddScoped(typeof(IRepository<>), typeof(Repository<>))` |
| Testability           | Mock `IRepository` in unit tests                     |
| Note                  | `SaveChanges` is typically in Unit of Work, not repo |
