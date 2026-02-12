# Private, Readonly & Const Fields

## Why Field Access Modifiers Matter in Entities

Controlling access to entity properties enforces **business rules at the model level**. Instead of letting any code modify any field, you ensure data integrity through encapsulation.

---

## Private Setters

Allow reading from outside but only modification from **within the class**:

```csharp
public class Order
{
    public int Id { get; private set; }                        // Only EF can set via constructor
    public decimal Total { get; private set; }                 // Only methods can modify
    public OrderStatus Status { get; private set; } = OrderStatus.Pending;
    public DateTime CreatedAt { get; private set; } = DateTime.UtcNow;

    private readonly List<OrderItem> _items = new();
    public IReadOnlyCollection<OrderItem> Items => _items.AsReadOnly();

    // Only this method can add items and recalculate total
    public void AddItem(int productId, decimal price, int quantity)
    {
        if (quantity <= 0)
            throw new ArgumentException("Quantity must be positive");

        _items.Add(new OrderItem(productId, price, quantity));
        Total = _items.Sum(i => i.Price * i.Quantity);
    }

    public void Cancel()
    {
        if (Status == OrderStatus.Shipped)
            throw new InvalidOperationException("Cannot cancel a shipped order");

        Status = OrderStatus.Cancelled;
    }
}
```

```csharp
// Usage
var order = new Order();
order.AddItem(productId: 1, price: 29.99m, quantity: 2);
order.AddItem(productId: 2, price: 49.99m, quantity: 1);

// order.Total = 0;      ❌ Compile error: private setter
// order.Status = ...;    ❌ Compile error: private setter
order.Cancel();           // ✅ Only through defined methods
```

### EF Core with Private Setters

EF Core can still set private properties through reflection:

```csharp
public class ProductConfiguration : IEntityTypeConfiguration<Product>
{
    public void Configure(EntityTypeBuilder<Product> builder)
    {
        // EF can access private setters
        builder.Property(p => p.CreatedAt);

        // For private backing fields
        builder.Property("_total")
            .HasColumnName("Total");
    }
}
```

---

## Backing Fields

Use private fields that EF Core maps directly:

```csharp
public class ShoppingCart
{
    public int Id { get; private set; }

    // Private backing field for the collection
    private readonly List<CartItem> _items = new();

    // Public read-only view
    public IReadOnlyCollection<CartItem> Items => _items.AsReadOnly();

    // Private backing field for computed value
    private decimal _total;
    public decimal Total => _total;

    public void AddItem(Product product, int quantity)
    {
        var existing = _items.FirstOrDefault(i => i.ProductId == product.Id);
        if (existing is not null)
        {
            existing.IncreaseQuantity(quantity);
        }
        else
        {
            _items.Add(new CartItem(product.Id, product.Price, quantity));
        }
        RecalculateTotal();
    }

    public void RemoveItem(int productId)
    {
        _items.RemoveAll(i => i.ProductId == productId);
        RecalculateTotal();
    }

    private void RecalculateTotal()
    {
        _total = _items.Sum(i => i.Price * i.Quantity);
    }
}

// EF Configuration for backing fields
public class ShoppingCartConfiguration : IEntityTypeConfiguration<ShoppingCart>
{
    public void Configure(EntityTypeBuilder<ShoppingCart> builder)
    {
        builder.HasMany(c => c.Items)
            .WithOne()
            .HasForeignKey("ShoppingCartId");

        // Tell EF to use the backing field
        builder.Navigation(c => c.Items)
            .UsePropertyAccessMode(PropertyAccessMode.Field);
    }
}
```

---

## Init-Only Properties

Properties that can only be set during object creation:

```csharp
public class User
{
    public int Id { get; init; }                    // Set once, never changed
    public string Email { get; init; } = string.Empty;  // Immutable after creation
    public DateTime CreatedAt { get; init; } = DateTime.UtcNow;

    public string Name { get; set; } = string.Empty;      // Can be changed
    public string? Bio { get; set; }                        // Can be changed
}

// Usage
var user = new User
{
    Email = "ahmed@email.com",   // ✅ Set during creation
    Name = "Ahmed"
};

user.Name = "Ahmed Hassan";     // ✅ Regular setter, can change
// user.Email = "new@email.com"; ❌ Compile error: init-only
```

---

## Const and Static Readonly

For values that never change:

```csharp
public class Order
{
    // Compile-time constant - baked into IL
    public const int MaxItems = 100;
    public const decimal MinOrderAmount = 10.00m;

    // Runtime constant - set once in static constructor
    public static readonly int MaxRetries = 3;
    public static readonly TimeSpan Timeout = TimeSpan.FromMinutes(30);
}

public class Product
{
    public const int MaxNameLength = 200;
    public const int MaxDescriptionLength = 2000;
    public const decimal MaxPrice = 999_999.99m;

    public string Name { get; set; } = string.Empty;

    public void SetName(string name)
    {
        if (name.Length > MaxNameLength)
            throw new ArgumentException($"Name cannot exceed {MaxNameLength} characters");
        Name = name;
    }
}
```

### Const vs Static Readonly

| Feature            | `const`                    | `static readonly`         |
|-------------------|---------------------------|---------------------------|
| Set when?          | Compile time              | Runtime (constructor)     |
| Types supported    | Primitives, string        | Any type                  |
| Can use `new`?     | No                        | Yes                       |
| Stored where?      | Inlined at call site      | In memory                 |
| Change requires    | Recompile all consumers   | Only recompile declaring assembly |

```csharp
// const: value is baked into every assembly that references it
public const string DefaultRole = "User";

// static readonly: value is read from the declaring assembly at runtime
public static readonly string[] AllowedRoles = { "User", "Admin", "Moderator" };
public static readonly Regex EmailRegex = new(@"^[^@]+@[^@]+\.[^@]+$", RegexOptions.Compiled);
```

---

## Required Members (C# 11)

Mark properties that must be set during construction:

```csharp
public class Product
{
    public int Id { get; set; }

    public required string Name { get; set; }     // Must be set
    public required decimal Price { get; set; }    // Must be set
    public string? Description { get; set; }       // Optional
}

// Usage
var product = new Product
{
    Name = "Laptop",    // ✅ Required
    Price = 999.99m     // ✅ Required
    // Description is optional
};

// var product = new Product { Name = "Laptop" };
// ❌ Compile error: 'Price' is required
```

---

## Practical Entity Example

```csharp
public class BankAccount
{
    public const decimal MinBalance = 0m;
    public const decimal MaxTransactionAmount = 50_000m;
    public static readonly TimeSpan TransactionCooldown = TimeSpan.FromSeconds(30);

    public int Id { get; private set; }
    public string AccountNumber { get; init; } = string.Empty;  // Immutable
    public decimal Balance { get; private set; }                 // Only through methods
    public bool IsActive { get; private set; } = true;
    public DateTime CreatedAt { get; init; } = DateTime.UtcNow;

    private readonly List<Transaction> _transactions = new();
    public IReadOnlyCollection<Transaction> Transactions => _transactions.AsReadOnly();

    public void Deposit(decimal amount)
    {
        if (amount <= 0)
            throw new ArgumentException("Amount must be positive");
        if (amount > MaxTransactionAmount)
            throw new ArgumentException($"Cannot exceed {MaxTransactionAmount}");

        Balance += amount;
        _transactions.Add(new Transaction("Deposit", amount, Balance));
    }

    public void Withdraw(decimal amount)
    {
        if (amount <= 0)
            throw new ArgumentException("Amount must be positive");
        if (Balance - amount < MinBalance)
            throw new InvalidOperationException("Insufficient funds");

        Balance -= amount;
        _transactions.Add(new Transaction("Withdrawal", -amount, Balance));
    }

    public void Freeze() => IsActive = false;
    public void Unfreeze() => IsActive = true;
}
```

---

## Summary

| Modifier            | Purpose                                              |
|--------------------|------------------------------------------------------|
| `private set`       | Only settable within the class                       |
| `init`              | Only settable during object creation                 |
| `required`          | Must be set during creation (C# 11)                 |
| Backing field       | Private field mapped by EF Core                      |
| `IReadOnlyCollection` | Expose collection without allowing modification   |
| `const`             | Compile-time constant (primitives/string)            |
| `static readonly`   | Runtime constant (any type, set once)                |
