# Entities & Base Properties

## What Are Entities?

Entities are **C# classes that map to database tables**. Each instance of an entity represents a row in the table. Each property maps to a column.

---

## Base Entity Pattern

Most entities share common properties (Id, timestamps, soft delete). Define them once in a base class:

```csharp
public abstract class BaseEntity
{
    public int Id { get; set; }
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime? UpdatedAt { get; set; }
    public bool IsDeleted { get; set; }
    public DateTime? DeletedAt { get; set; }
}
```

All entities inherit from this:

```csharp
public class User : BaseEntity
{
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public string PasswordHash { get; set; } = string.Empty;
}

public class Product : BaseEntity
{
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int CategoryId { get; set; }
    public Category Category { get; set; } = null!;
}

public class Order : BaseEntity
{
    public decimal Total { get; set; }
    public OrderStatus Status { get; set; }
    public int UserId { get; set; }
    public User User { get; set; } = null!;
    public ICollection<OrderItem> Items { get; set; } = new List<OrderItem>();
}
```

---

## Extended Base Entity with Audit Fields

```csharp
public abstract class BaseEntity
{
    public int Id { get; set; }
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime? UpdatedAt { get; set; }
    public bool IsDeleted { get; set; }
    public DateTime? DeletedAt { get; set; }
}

public abstract class AuditableEntity : BaseEntity
{
    public string? CreatedBy { get; set; }       // Who created it
    public string? UpdatedBy { get; set; }       // Who last updated it
    public string? DeletedBy { get; set; }       // Who deleted it
}
```

```csharp
// Regular entity - just needs basic tracking
public class Category : BaseEntity
{
    public string Name { get; set; } = string.Empty;
    public ICollection<Product> Products { get; set; } = new List<Product>();
}

// Sensitive entity - needs full audit trail
public class Order : AuditableEntity
{
    public decimal Total { get; set; }
    public OrderStatus Status { get; set; }
}
```

---

## Auto-Setting Base Properties

Override `SaveChangesAsync` to automatically populate base fields:

```csharp
public class AppDbContext : DbContext
{
    private readonly IHttpContextAccessor _httpContextAccessor;

    public AppDbContext(
        DbContextOptions<AppDbContext> options,
        IHttpContextAccessor httpContextAccessor) : base(options)
    {
        _httpContextAccessor = httpContextAccessor;
    }

    public override async Task<int> SaveChangesAsync(CancellationToken cancellationToken = default)
    {
        var currentUser = _httpContextAccessor.HttpContext?.User
            .FindFirst(ClaimTypes.NameIdentifier)?.Value;

        foreach (var entry in ChangeTracker.Entries<BaseEntity>())
        {
            switch (entry.State)
            {
                case EntityState.Added:
                    entry.Entity.CreatedAt = DateTime.UtcNow;
                    entry.Entity.IsDeleted = false;
                    break;

                case EntityState.Modified:
                    entry.Entity.UpdatedAt = DateTime.UtcNow;
                    break;

                case EntityState.Deleted:
                    // Convert hard delete to soft delete
                    entry.State = EntityState.Modified;
                    entry.Entity.IsDeleted = true;
                    entry.Entity.DeletedAt = DateTime.UtcNow;
                    break;
            }
        }

        // Set audit fields for auditable entities
        foreach (var entry in ChangeTracker.Entries<AuditableEntity>())
        {
            switch (entry.State)
            {
                case EntityState.Added:
                    entry.Entity.CreatedBy = currentUser;
                    break;

                case EntityState.Modified:
                    entry.Entity.UpdatedBy = currentUser;
                    if (entry.Entity.IsDeleted)
                        entry.Entity.DeletedBy = currentUser;
                    break;
            }
        }

        return await base.SaveChangesAsync(cancellationToken);
    }
}
```

---

## Generic Id Type

If you want flexibility between `int`, `Guid`, or `long` for Ids:

```csharp
public abstract class BaseEntity<TId> where TId : struct
{
    public TId Id { get; set; }
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime? UpdatedAt { get; set; }
    public bool IsDeleted { get; set; }
}

// Integer Id
public class Product : BaseEntity<int>
{
    public string Name { get; set; } = string.Empty;
}

// Guid Id
public class AuditLog : BaseEntity<Guid>
{
    public string Action { get; set; } = string.Empty;
    public string Details { get; set; } = string.Empty;
}
```

---

## Entity Design Best Practices

### Encapsulation

```csharp
public class Order : BaseEntity
{
    public decimal Total { get; private set; }  // Only modifiable through methods
    public OrderStatus Status { get; private set; } = OrderStatus.Pending;

    private readonly List<OrderItem> _items = new();
    public IReadOnlyCollection<OrderItem> Items => _items.AsReadOnly();

    public void AddItem(Product product, int quantity)
    {
        var item = new OrderItem(product.Id, product.Price, quantity);
        _items.Add(item);
        RecalculateTotal();
    }

    public void RemoveItem(int productId)
    {
        _items.RemoveAll(i => i.ProductId == productId);
        RecalculateTotal();
    }

    public void MarkAsShipped()
    {
        if (Status != OrderStatus.Processing)
            throw new InvalidOperationException("Order must be processing to ship");
        Status = OrderStatus.Shipped;
    }

    private void RecalculateTotal()
    {
        Total = _items.Sum(i => i.Price * i.Quantity);
    }
}
```

### Value Objects

Small objects that don't have identity — defined by their values:

```csharp
public record Address(
    string Street,
    string City,
    string State,
    string ZipCode,
    string Country);

public record Money(decimal Amount, string Currency);

public class User : BaseEntity
{
    public string Name { get; set; } = string.Empty;
    public Address? ShippingAddress { get; set; }  // Owned type
    public Address? BillingAddress { get; set; }
}

// Configuration
public class UserConfiguration : IEntityTypeConfiguration<User>
{
    public void Configure(EntityTypeBuilder<User> builder)
    {
        builder.OwnsOne(u => u.ShippingAddress, address =>
        {
            address.Property(a => a.Street).HasColumnName("ShippingStreet");
            address.Property(a => a.City).HasColumnName("ShippingCity");
            address.Property(a => a.State).HasColumnName("ShippingState");
            address.Property(a => a.ZipCode).HasColumnName("ShippingZipCode");
            address.Property(a => a.Country).HasColumnName("ShippingCountry");
        });
    }
}
```

---

## Configuring the Base Entity

```csharp
public class BaseEntityConfiguration<T> : IEntityTypeConfiguration<T> where T : BaseEntity
{
    public virtual void Configure(EntityTypeBuilder<T> builder)
    {
        builder.HasKey(e => e.Id);

        builder.Property(e => e.CreatedAt)
            .IsRequired()
            .HasDefaultValueSql("GETUTCDATE()");

        builder.Property(e => e.UpdatedAt)
            .IsRequired(false);

        builder.Property(e => e.IsDeleted)
            .HasDefaultValue(false);

        // Global query filter: auto-exclude soft-deleted entities
        builder.HasQueryFilter(e => !e.IsDeleted);
    }
}

// Product configuration inherits base configuration
public class ProductConfiguration : BaseEntityConfiguration<Product>
{
    public override void Configure(EntityTypeBuilder<Product> builder)
    {
        base.Configure(builder);  // Apply base config

        builder.Property(p => p.Name).IsRequired().HasMaxLength(200);
        builder.Property(p => p.Price).HasPrecision(18, 2);
    }
}
```

---

## Summary

| Concept                   | Description                                        |
|--------------------------|-----------------------------------------------------|
| Base Entity               | Shared properties (Id, timestamps, soft delete)     |
| Auditable Entity          | Base + CreatedBy, UpdatedBy fields                  |
| Auto-set in SaveChanges   | Override SaveChangesAsync for timestamps/audit       |
| Encapsulation             | Use private setters and methods for business rules   |
| Value Objects             | `OwnsOne` for address, money, etc.                  |
| Generic Id                | `BaseEntity<TId>` for flexible Id types             |
| Global query filter       | `HasQueryFilter(e => !e.IsDeleted)` for soft delete |
