# Stored Procedures

## What Are Stored Procedures?

A stored procedure is a **precompiled SQL script stored in the database** that you can call by name. It runs on the database server, not in your application, and can accept parameters and return results.

```
Regular query from C#:
  App → Send SQL text → Database parses + compiles + executes → Returns results
  (Parse and compile on every call)

Stored procedure:
  App → "EXEC GetProducts @category=5" → Database executes precompiled plan → Returns results
  (Compiled once, executed many times)
```

---

## Why Use Stored Procedures?

| Advantage                | Description                                      |
|-------------------------|--------------------------------------------------|
| Performance              | Precompiled execution plan, reduced parsing      |
| Security                 | Grant execute permission without table access    |
| Complex logic            | Multi-step operations in pure SQL                |
| Reduced network traffic  | Send procedure name instead of long SQL          |
| Centralized logic        | Business rules enforced at database level        |

| Disadvantage             | Description                                      |
|-------------------------|--------------------------------------------------|
| Hard to version control  | Lives in database, not in source code            |
| Different language        | T-SQL vs C# — different skill set               |
| Testing                  | Harder to unit test than C# code                 |
| Portability              | SQL Server procedures don't work on PostgreSQL   |
| Debugging                | Less tooling than C# debugging                   |

---

## Creating Stored Procedures

### Via EF Core Migration

```csharp
public partial class AddGetProductsByCategoryProc : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.Sql(@"
            CREATE PROCEDURE GetProductsByCategory
                @CategoryId INT,
                @MinPrice DECIMAL(18,2) = 0
            AS
            BEGIN
                SET NOCOUNT ON;

                SELECT
                    p.Id,
                    p.Name,
                    p.Price,
                    c.Name AS CategoryName
                FROM Products p
                INNER JOIN Categories c ON c.Id = p.CategoryId
                WHERE p.CategoryId = @CategoryId
                    AND p.Price >= @MinPrice
                    AND p.IsDeleted = 0
                ORDER BY p.Name;
            END
        ");
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.Sql("DROP PROCEDURE IF EXISTS GetProductsByCategory;");
    }
}
```

### More Complex Procedure

```sql
CREATE PROCEDURE CreateOrderWithItems
    @CustomerId INT,
    @Items NVARCHAR(MAX)  -- JSON array
AS
BEGIN
    SET NOCOUNT ON;
    BEGIN TRANSACTION;

    BEGIN TRY
        -- Create order
        DECLARE @OrderId INT;

        INSERT INTO Orders (CustomerId, Status, CreatedAt, TotalAmount)
        VALUES (@CustomerId, 'Pending', GETUTCDATE(), 0);

        SET @OrderId = SCOPE_IDENTITY();

        -- Parse JSON and insert items
        INSERT INTO OrderItems (OrderId, ProductId, Quantity, Price)
        SELECT
            @OrderId,
            JSON_VALUE(item.value, '$.productId'),
            JSON_VALUE(item.value, '$.quantity'),
            p.Price * JSON_VALUE(item.value, '$.quantity')
        FROM OPENJSON(@Items) AS item
        INNER JOIN Products p ON p.Id = JSON_VALUE(item.value, '$.productId');

        -- Update order total
        UPDATE Orders
        SET TotalAmount = (
            SELECT SUM(Price) FROM OrderItems WHERE OrderId = @OrderId
        )
        WHERE Id = @OrderId;

        -- Update inventory
        UPDATE p
        SET p.StockQuantity = p.StockQuantity - CAST(JSON_VALUE(item.value, '$.quantity') AS INT)
        FROM Products p
        INNER JOIN OPENJSON(@Items) AS item ON p.Id = JSON_VALUE(item.value, '$.productId');

        COMMIT TRANSACTION;

        -- Return the created order
        SELECT * FROM Orders WHERE Id = @OrderId;
    END TRY
    BEGIN CATCH
        ROLLBACK TRANSACTION;
        THROW;
    END CATCH
END
```

---

## Calling Stored Procedures from EF Core

### Returning Entities (FromSqlRaw)

```csharp
// Procedure returns columns matching Product entity
var products = await _context.Products
    .FromSqlRaw("EXEC GetProductsByCategory @p0, @p1", categoryId, minPrice)
    .ToListAsync();

// With named parameters
var products = await _context.Products
    .FromSqlRaw(
        "EXEC GetProductsByCategory @CategoryId = {0}, @MinPrice = {1}",
        categoryId, minPrice)
    .ToListAsync();

// Using SqlParameter for more control
var categoryParam = new SqlParameter("@CategoryId", categoryId);
var priceParam = new SqlParameter("@MinPrice", minPrice);

var products = await _context.Products
    .FromSqlRaw("EXEC GetProductsByCategory @CategoryId, @MinPrice",
        categoryParam, priceParam)
    .ToListAsync();
```

### Returning Custom DTOs (Keyless Entities)

```csharp
// Register keyless entity for procedure results
[Keyless]
public class ProductSummary
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string CategoryName { get; set; } = string.Empty;
}

// Register in DbContext
public DbSet<ProductSummary> ProductSummaries => Set<ProductSummary>();

protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<ProductSummary>().HasNoKey().ToView(null);
}

// Call
var summaries = await _context.ProductSummaries
    .FromSqlRaw("EXEC GetProductsByCategory @p0, @p1", categoryId, 0m)
    .ToListAsync();
```

### Non-Query Procedures (No Results)

```csharp
// ExecuteSqlRawAsync for procedures that don't return data
await _context.Database.ExecuteSqlRawAsync(
    "EXEC CleanupExpiredTokens @CutoffDate = {0}",
    DateTime.UtcNow.AddDays(-30));

// With output parameter
var rowsDeleted = new SqlParameter
{
    ParameterName = "@RowsDeleted",
    SqlDbType = SqlDbType.Int,
    Direction = ParameterDirection.Output
};

await _context.Database.ExecuteSqlRawAsync(
    "EXEC CleanupExpiredTokens @CutoffDate = {0}, @RowsDeleted = @RowsDeleted OUTPUT",
    DateTime.UtcNow.AddDays(-30), rowsDeleted);

Console.WriteLine($"Deleted {rowsDeleted.Value} tokens");
```

### Using ADO.NET Directly

For full control (multiple result sets, output parameters):

```csharp
public async Task<OrderResult> CreateOrderAsync(int customerId, string itemsJson)
{
    await using var connection = _context.Database.GetDbConnection();
    await connection.OpenAsync();

    await using var command = connection.CreateCommand();
    command.CommandText = "CreateOrderWithItems";
    command.CommandType = CommandType.StoredProcedure;

    command.Parameters.Add(new SqlParameter("@CustomerId", customerId));
    command.Parameters.Add(new SqlParameter("@Items", itemsJson));

    await using var reader = await command.ExecuteReaderAsync();

    if (await reader.ReadAsync())
    {
        return new OrderResult
        {
            Id = reader.GetInt32(reader.GetOrdinal("Id")),
            TotalAmount = reader.GetDecimal(reader.GetOrdinal("TotalAmount")),
            Status = reader.GetString(reader.GetOrdinal("Status"))
        };
    }

    throw new InvalidOperationException("Order creation failed");
}
```

---

## Service Pattern with Stored Procedures

```csharp
public interface IReportService
{
    Task<List<SalesReport>> GetMonthlySalesAsync(int year, int month);
    Task<DashboardStats> GetDashboardStatsAsync();
}

public class ReportService : IReportService
{
    private readonly AppDbContext _context;

    public ReportService(AppDbContext context) => _context = context;

    public async Task<List<SalesReport>> GetMonthlySalesAsync(int year, int month)
    {
        return await _context.Set<SalesReport>()
            .FromSqlRaw("EXEC GetMonthlySales @Year = {0}, @Month = {1}", year, month)
            .ToListAsync();
    }

    public async Task<DashboardStats> GetDashboardStatsAsync()
    {
        var stats = await _context.Set<DashboardStats>()
            .FromSqlRaw("EXEC GetDashboardStats")
            .ToListAsync();

        return stats.First();
    }
}
```

---

## When to Use Stored Procedures vs EF Core

```
Use Stored Procedures when:
  ✓ Complex multi-step operations (order + items + inventory in one call)
  ✓ Performance-critical reports and aggregations
  ✓ DBA-managed security (grant EXEC only, no direct table access)
  ✓ Legacy database with existing procedures
  ✓ Operations that benefit from set-based SQL logic

Use EF Core LINQ when:
  ✓ Standard CRUD operations
  ✓ Simple queries with filters and pagination
  ✓ Type safety and compile-time checking
  ✓ Code-first development
  ✓ Portability across database providers
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Stored procedure           | Precompiled SQL script stored in database         |
| `FromSqlRaw()`            | Execute procedure and map to entities/DTOs        |
| `ExecuteSqlRawAsync()`     | Execute procedure without return data             |
| Keyless entity             | DTO for procedure results (`[Keyless]`)           |
| Output parameters          | Get values back from procedure                    |
| ADO.NET                    | Direct access for complex scenarios               |
| Migration                  | Create procedures via `migrationBuilder.Sql()`    |
| Use for                    | Complex operations, reports, performance-critical |
