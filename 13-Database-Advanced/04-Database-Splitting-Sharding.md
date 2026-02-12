# Database Splitting & Sharding

## Why Split a Database?

As your application grows, a single database becomes a bottleneck — too many reads, too many writes, too much data. Splitting distributes the load across multiple databases.

```
Single Database (small app):
  App → [Users, Products, Orders, Analytics] → 1 Database
  Works fine until millions of rows / thousands of concurrent users

Split Database (scaling):
  App → [Users, Auth]       → Auth Database
  App → [Products, Orders]  → Main Database
  App → [Logs, Analytics]   → Analytics Database
  Each database handles less load
```

---

## Strategies

| Strategy               | What It Does                                    | When to Use                        |
|-----------------------|------------------------------------------------|------------------------------------|
| Vertical Splitting     | Different tables in different databases        | Separate concerns (auth vs orders) |
| Horizontal Sharding    | Same table split across databases by key       | Huge tables (millions+ rows)       |
| Read Replicas          | Read from replicas, write to primary           | Heavy read workload                |
| Table Partitioning     | Split a table within the same database         | Large tables, moderate scale       |

---

## Vertical Splitting (Multiple DbContexts)

Separate domains into different databases:

```csharp
// Auth Database
public class AuthDbContext : DbContext
{
    public DbSet<User> Users => Set<User>();
    public DbSet<Role> Roles => Set<Role>();
    public DbSet<RefreshToken> RefreshTokens => Set<RefreshToken>();

    public AuthDbContext(DbContextOptions<AuthDbContext> options) : base(options) { }
}

// Main Database
public class AppDbContext : DbContext
{
    public DbSet<Product> Products => Set<Product>();
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<Category> Categories => Set<Category>();

    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }
}

// Analytics Database
public class AnalyticsDbContext : DbContext
{
    public DbSet<PageView> PageViews => Set<PageView>();
    public DbSet<EventLog> EventLogs => Set<EventLog>();

    public AnalyticsDbContext(DbContextOptions<AnalyticsDbContext> options) : base(options) { }
}
```

### Registration

```csharp
// Program.cs — each context points to a different database
builder.Services.AddDbContext<AuthDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("AuthDb")));

builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("MainDb")));

builder.Services.AddDbContext<AnalyticsDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("AnalyticsDb")));
```

```json
{
  "ConnectionStrings": {
    "AuthDb": "Server=db1;Database=AuthDb;...",
    "MainDb": "Server=db1;Database=MainDb;...",
    "AnalyticsDb": "Server=db2;Database=AnalyticsDb;..."
  }
}
```

---

## Read/Write Splitting (Read Replicas)

Route read queries to replicas, write queries to the primary:

```csharp
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    // Override to use read replica for queries
    public IQueryable<T> ReadOnly<T>() where T : class
        => Set<T>().AsNoTracking();
}
```

### Using Interceptors for Automatic Routing

```csharp
public class ReadWriteSplitInterceptor : DbCommandInterceptor
{
    private readonly string _readConnectionString;
    private readonly string _writeConnectionString;

    public ReadWriteSplitInterceptor(
        string readConnectionString,
        string writeConnectionString)
    {
        _readConnectionString = readConnectionString;
        _writeConnectionString = writeConnectionString;
    }

    public override InterceptionResult<DbDataReader> ReaderExecuting(
        DbCommand command,
        CommandEventData eventData,
        InterceptionResult<DbDataReader> result)
    {
        // Route SELECT queries to read replica
        if (command.CommandText.TrimStart().StartsWith("SELECT", StringComparison.OrdinalIgnoreCase))
        {
            command.Connection!.ConnectionString = _readConnectionString;
        }
        else
        {
            command.Connection!.ConnectionString = _writeConnectionString;
        }

        return result;
    }
}
```

### Simple Read/Write Service Pattern

```csharp
public class ProductService
{
    private readonly AppDbContext _writeContext;
    private readonly ReadOnlyDbContext _readContext;

    public ProductService(AppDbContext writeContext, ReadOnlyDbContext readContext)
    {
        _writeContext = writeContext;
        _readContext = readContext;
    }

    // Reads go to replica
    public async Task<List<ProductDto>> GetAllAsync()
    {
        return await _readContext.Products
            .AsNoTracking()
            .Select(p => new ProductDto(p.Id, p.Name, p.Price))
            .ToListAsync();
    }

    // Writes go to primary
    public async Task<Product> CreateAsync(CreateProductDto dto)
    {
        var product = new Product { Name = dto.Name, Price = dto.Price };
        _writeContext.Products.Add(product);
        await _writeContext.SaveChangesAsync();
        return product;
    }
}
```

---

## Horizontal Sharding

Split the same table across databases based on a shard key:

```
Shard by CustomerId:
  Shard 1 (customers 1-10000):    Orders for customer 1-10000
  Shard 2 (customers 10001-20000): Orders for customer 10001-20000
  Shard 3 (customers 20001+):     Orders for customer 20001+

Each shard has the SAME schema, different data.
```

### Shard Router

```csharp
public class ShardRouter
{
    private readonly Dictionary<int, string> _shardMap;

    public ShardRouter(IConfiguration config)
    {
        _shardMap = new Dictionary<int, string>
        {
            { 0, config.GetConnectionString("Shard0")! },
            { 1, config.GetConnectionString("Shard1")! },
            { 2, config.GetConnectionString("Shard2")! }
        };
    }

    public string GetConnectionString(int customerId)
    {
        var shardIndex = customerId % _shardMap.Count;  // Simple modulo sharding
        return _shardMap[shardIndex];
    }

    public AppDbContext GetContext(int customerId)
    {
        var connectionString = GetConnectionString(customerId);
        var options = new DbContextOptionsBuilder<AppDbContext>()
            .UseSqlServer(connectionString)
            .Options;

        return new AppDbContext(options);
    }
}
```

### Using the Shard Router

```csharp
public class OrderService
{
    private readonly ShardRouter _shardRouter;

    public OrderService(ShardRouter shardRouter)
        => _shardRouter = shardRouter;

    public async Task<Order> CreateOrderAsync(int customerId, CreateOrderDto dto)
    {
        await using var context = _shardRouter.GetContext(customerId);

        var order = new Order { CustomerId = customerId };
        context.Orders.Add(order);
        await context.SaveChangesAsync();

        return order;
    }

    public async Task<List<Order>> GetOrdersAsync(int customerId)
    {
        await using var context = _shardRouter.GetContext(customerId);

        return await context.Orders
            .Where(o => o.CustomerId == customerId)
            .ToListAsync();
    }
}
```

---

## Table Partitioning (Within Same Database)

Split a large table into partitions without application code changes:

```sql
-- SQL Server: Partition by date range
CREATE PARTITION FUNCTION OrderDatePF (datetime2)
AS RANGE RIGHT FOR VALUES (
    '2023-01-01', '2024-01-01', '2025-01-01'
);

CREATE PARTITION SCHEME OrderDatePS
AS PARTITION OrderDatePF
ALL TO ([PRIMARY]);

CREATE TABLE Orders (
    Id int IDENTITY PRIMARY KEY,
    OrderDate datetime2 NOT NULL,
    CustomerId int,
    TotalAmount decimal(18,2)
) ON OrderDatePS (OrderDate);

-- Queries automatically target the right partition:
-- SELECT * FROM Orders WHERE OrderDate > '2024-06-01'
-- → Only scans 2024+ partition, skips older data
```

---

## Choosing a Strategy

```
Small app (< 1M rows):
  → Single database is fine
  → Focus on indexing

Growing app (1-10M rows):
  → Vertical splitting (separate auth, analytics)
  → Read replicas for heavy reads
  → Table partitioning for large tables

Large app (10M+ rows):
  → Horizontal sharding for huge tables
  → Multiple read replicas
  → Consider dedicated databases per service (microservices)
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Vertical splitting         | Different tables in different databases           |
| Horizontal sharding        | Same table across databases by shard key          |
| Read replicas              | Read from replicas, write to primary              |
| Table partitioning         | Split table within same database (transparent)    |
| Multiple DbContexts        | EF Core pattern for vertical splitting            |
| Shard key                  | Column used to determine which shard (e.g., userId) |
| Shard router               | Routes queries to correct database                |
| Consistency challenge       | Cross-shard queries and transactions are hard     |
| Start simple               | Don't shard until you actually need to            |
