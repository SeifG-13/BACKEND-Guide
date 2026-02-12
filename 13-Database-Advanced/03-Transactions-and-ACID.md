# Transactions & ACID Properties

## What Is a Transaction?

A transaction is a **group of database operations that must all succeed or all fail** together. If any operation in the group fails, all changes are rolled back — the database stays in its previous state.

```
Without Transaction:
  1. Deduct $100 from Account A  ✓ (saved)
  2. Add $100 to Account B      ✗ (server crash!)
  → $100 disappeared! Account A lost money, Account B didn't get it

With Transaction:
  BEGIN TRANSACTION
  1. Deduct $100 from Account A  ✓
  2. Add $100 to Account B      ✗ (server crash!)
  ROLLBACK
  → Both operations reversed. Account A still has its $100
```

---

## ACID Properties

| Property       | Meaning                                                    | Example                          |
|---------------|------------------------------------------------------------|---------------------------------|
| **A**tomicity  | All operations succeed or all fail (all-or-nothing)       | Transfer: both debit and credit  |
| **C**onsistency | Database moves from one valid state to another           | Balance never goes below 0       |
| **I**solation  | Concurrent transactions don't interfere with each other   | Two transfers don't corrupt data |
| **D**urability | Committed changes survive crashes                         | Saved data persists after reboot |

```
Atomicity:    "Do everything or nothing"
Consistency:  "Always follow the rules"
Isolation:    "Pretend you're the only one"
Durability:   "Once saved, it stays saved"
```

---

## EF Core — Implicit Transactions

`SaveChangesAsync()` automatically wraps all changes in a transaction:

```csharp
// EF Core handles this as a single transaction
var order = new Order { CustomerId = 1, TotalAmount = 150 };
_context.Orders.Add(order);

var orderItem = new OrderItem { OrderId = order.Id, ProductId = 5, Quantity = 2 };
_context.OrderItems.Add(orderItem);

var product = await _context.Products.FindAsync(5);
product!.StockQuantity -= 2;

// All 3 operations committed together — or all rolled back
await _context.SaveChangesAsync();
```

---

## Explicit Transactions

For more control, use `BeginTransactionAsync`:

```csharp
public async Task<Order> CreateOrderAsync(CreateOrderDto dto)
{
    await using var transaction = await _context.Database.BeginTransactionAsync();

    try
    {
        // 1. Create order
        var order = new Order
        {
            CustomerId = dto.CustomerId,
            Status = OrderStatus.Pending
        };
        _context.Orders.Add(order);
        await _context.SaveChangesAsync();

        // 2. Create order items and update stock
        foreach (var item in dto.Items)
        {
            var product = await _context.Products.FindAsync(item.ProductId)
                ?? throw new NotFoundException($"Product {item.ProductId} not found");

            if (product.StockQuantity < item.Quantity)
                throw new InvalidOperationException(
                    $"Insufficient stock for {product.Name}");

            product.StockQuantity -= item.Quantity;

            _context.OrderItems.Add(new OrderItem
            {
                OrderId = order.Id,
                ProductId = item.ProductId,
                Quantity = item.Quantity,
                Price = product.Price
            });
        }
        await _context.SaveChangesAsync();

        // 3. Process payment
        var payment = await _paymentService.ChargeAsync(
            dto.CustomerId, order.TotalAmount);

        if (!payment.Success)
            throw new PaymentFailedException("Payment declined");

        order.Status = OrderStatus.Confirmed;
        order.PaymentId = payment.Id;
        await _context.SaveChangesAsync();

        // All succeeded — commit
        await transaction.CommitAsync();
        return order;
    }
    catch
    {
        // Any failure — rollback everything
        await transaction.RollbackAsync();
        throw;
    }
}
```

---

## Transaction with Multiple DbContexts

```csharp
public async Task TransferFundsAsync(Guid fromId, Guid toId, decimal amount)
{
    // Shared connection and transaction
    await using var connection = new SqlConnection(_connectionString);
    await connection.OpenAsync();
    await using var transaction = await connection.BeginTransactionAsync();

    try
    {
        var options1 = new DbContextOptionsBuilder<AccountDbContext>()
            .UseSqlServer(connection).Options;
        var options2 = new DbContextOptionsBuilder<AuditDbContext>()
            .UseSqlServer(connection).Options;

        await using var accountDb = new AccountDbContext(options1);
        await using var auditDb = new AuditDbContext(options2);

        // Both contexts use the same transaction
        await accountDb.Database.UseTransactionAsync(transaction);
        await auditDb.Database.UseTransactionAsync(transaction);

        // Debit
        var fromAccount = await accountDb.Accounts.FindAsync(fromId);
        fromAccount!.Balance -= amount;
        await accountDb.SaveChangesAsync();

        // Credit
        var toAccount = await accountDb.Accounts.FindAsync(toId);
        toAccount!.Balance += amount;
        await accountDb.SaveChangesAsync();

        // Audit log
        auditDb.AuditLogs.Add(new AuditLog
        {
            Action = "Transfer",
            Details = $"${amount} from {fromId} to {toId}"
        });
        await auditDb.SaveChangesAsync();

        await transaction.CommitAsync();
    }
    catch
    {
        await transaction.RollbackAsync();
        throw;
    }
}
```

---

## Execution Strategy (Retry on Failure)

SQL Server can have transient failures. Use an execution strategy to auto-retry:

```csharp
// Program.cs
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(connectionString, sqlOptions =>
    {
        sqlOptions.EnableRetryOnFailure(
            maxRetryCount: 3,
            maxRetryDelay: TimeSpan.FromSeconds(10),
            errorNumbersToAdd: null);
    }));
```

When using explicit transactions with retry:

```csharp
public async Task CreateOrderWithRetryAsync(CreateOrderDto dto)
{
    var strategy = _context.Database.CreateExecutionStrategy();

    await strategy.ExecuteAsync(async () =>
    {
        await using var transaction = await _context.Database.BeginTransactionAsync();
        try
        {
            // ... all operations
            await transaction.CommitAsync();
        }
        catch
        {
            await transaction.RollbackAsync();
            throw;
        }
    });
}
```

---

## Isolation Levels

Control how transactions see each other's uncommitted changes:

| Level              | Dirty Read | Non-Repeatable Read | Phantom Read | Performance |
|-------------------|------------|--------------------|--------------| ------------|
| Read Uncommitted   | Yes        | Yes                | Yes          | Fastest     |
| Read Committed     | No         | Yes                | Yes          | Default     |
| Repeatable Read    | No         | No                 | Yes          | Slower      |
| Serializable       | No         | No                 | No           | Slowest     |
| Snapshot           | No         | No                 | No           | Good        |

```csharp
// Set isolation level
await using var transaction = await _context.Database
    .BeginTransactionAsync(IsolationLevel.RepeatableRead);
```

```
Dirty Read:           Reading uncommitted changes from another transaction
Non-Repeatable Read:  Same query returns different data (row modified by another tx)
Phantom Read:         Same query returns different number of rows (rows added/deleted)
```

---

## Savepoints

Partial rollback within a transaction:

```csharp
await using var transaction = await _context.Database.BeginTransactionAsync();

try
{
    // Create order
    _context.Orders.Add(order);
    await _context.SaveChangesAsync();

    await transaction.CreateSavepointAsync("OrderCreated");

    try
    {
        // Try to apply discount
        await ApplyDiscountAsync(order);
        await _context.SaveChangesAsync();
    }
    catch
    {
        // Discount failed — roll back only the discount, keep the order
        await transaction.RollbackToSavepointAsync("OrderCreated");
    }

    await transaction.CommitAsync();
}
catch
{
    await transaction.RollbackAsync();
    throw;
}
```

---

## Concurrency Control (Optimistic Locking)

Prevent two users from overwriting each other's changes:

```csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }

    [Timestamp]
    public byte[] RowVersion { get; set; } = null!;  // Concurrency token
}

// EF Core checks RowVersion in WHERE clause:
// UPDATE Products SET Price = @new WHERE Id = @id AND RowVersion = @oldVersion
// If another user changed it → 0 rows affected → DbUpdateConcurrencyException
```

```csharp
public async Task UpdatePriceAsync(int id, decimal newPrice)
{
    var product = await _context.Products.FindAsync(id)
        ?? throw new NotFoundException();

    product.Price = newPrice;

    try
    {
        await _context.SaveChangesAsync();
    }
    catch (DbUpdateConcurrencyException)
    {
        // Another user modified this product — handle conflict
        throw new ConflictException("Product was modified by another user. Please refresh.");
    }
}
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Transaction                | Group of operations that succeed or fail together|
| ACID                       | Atomicity, Consistency, Isolation, Durability    |
| `SaveChangesAsync()`       | Implicit transaction (all changes at once)       |
| `BeginTransactionAsync()`  | Explicit transaction with manual control         |
| `CommitAsync()`            | Save all changes permanently                     |
| `RollbackAsync()`          | Undo all changes in the transaction              |
| Execution strategy          | Auto-retry on transient failures                |
| Isolation level             | Controls visibility between transactions        |
| Savepoint                   | Partial rollback within a transaction           |
| Optimistic concurrency      | RowVersion prevents overwriting changes         |
