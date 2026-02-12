# Delete Behaviors (Cascade, Restrict, SetNull, NoAction)

## What Are Delete Behaviors?

Delete behavior defines **what happens to child entities** when the parent entity is deleted. For example, if you delete a `Category`, what happens to its `Products`?

---

## Delete Behavior Options

| Behavior          | Parent Deleted                              | FK in Database      |
|-------------------|---------------------------------------------|---------------------|
| `Cascade`         | Children are **automatically deleted**      | `ON DELETE CASCADE` |
| `Restrict`        | **Prevents deletion** if children exist     | `ON DELETE RESTRICT` |
| `SetNull`         | Children's FK is **set to NULL**            | `ON DELETE SET NULL` |
| `NoAction`        | **No automatic action** (may throw error)   | `ON DELETE NO ACTION` |
| `ClientSetNull`   | FK set to null **by EF Core** (not DB)      | No DB constraint    |
| `ClientCascade`   | Children deleted **by EF Core** (not DB)    | No DB constraint    |
| `ClientNoAction`  | **EF does nothing** (you handle it)         | No DB constraint    |

---

## Cascade Delete

When the parent is deleted, **all children are automatically deleted** by the database.

```csharp
// If you delete an Order, all OrderItems are automatically deleted
builder.HasOne(item => item.Order)
    .WithMany(order => order.Items)
    .HasForeignKey(item => item.OrderId)
    .OnDelete(DeleteBehavior.Cascade);
```

```
DELETE Order (Id=1)
  └── Automatically deletes: OrderItem (OrderId=1)
  └── Automatically deletes: OrderItem (OrderId=1)
  └── Automatically deletes: OrderItem (OrderId=1)
```

**When to use:** Parent-child relationships where children have no meaning without the parent (Order → OrderItems, Blog → Comments).

**Danger:** Can cause **cascading chain reactions**:
```
Delete User → Delete Orders → Delete OrderItems → Delete Reviews...
```

---

## Restrict

**Prevents deletion** if any children exist. You must delete the children first.

```csharp
// Cannot delete a Category if it has Products
builder.HasOne(p => p.Category)
    .WithMany(c => c.Products)
    .HasForeignKey(p => p.CategoryId)
    .OnDelete(DeleteBehavior.Restrict);
```

```
DELETE Category (Id=1) → ❌ ERROR: Cannot delete, Products exist
DELETE all Products in Category 1 first → then DELETE Category (Id=1) → ✅ OK
```

**When to use:** When children should NOT be silently deleted (Category → Products, Department → Employees).

---

## SetNull

When the parent is deleted, the child's FK is **set to NULL**. The FK must be nullable.

```csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;

    public int? CategoryId { get; set; }  // Must be nullable!
    public Category? Category { get; set; }
}

builder.HasOne(p => p.Category)
    .WithMany(c => c.Products)
    .HasForeignKey(p => p.CategoryId)
    .OnDelete(DeleteBehavior.SetNull);
```

```
DELETE Category (Id=3)
  └── Product.CategoryId = NULL  (product still exists, just uncategorized)
  └── Product.CategoryId = NULL
```

**When to use:** When children can exist independently (Product without a Category, Employee without a Manager).

---

## NoAction

The database does **nothing** automatically. If the FK constraint is violated, the database throws an error.

```csharp
builder.HasOne(p => p.Category)
    .WithMany(c => c.Products)
    .HasForeignKey(p => p.CategoryId)
    .OnDelete(DeleteBehavior.NoAction);
```

**When to use:** When you want full manual control over deletion logic.

---

## Practical Examples

### E-Commerce Schema

```csharp
public class AppDbContext : DbContext
{
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // User → Orders: Restrict (don't silently delete orders)
        modelBuilder.Entity<Order>()
            .HasOne(o => o.User)
            .WithMany(u => u.Orders)
            .HasForeignKey(o => o.UserId)
            .OnDelete(DeleteBehavior.Restrict);

        // Order → OrderItems: Cascade (items meaningless without order)
        modelBuilder.Entity<OrderItem>()
            .HasOne(i => i.Order)
            .WithMany(o => o.Items)
            .HasForeignKey(i => i.OrderId)
            .OnDelete(DeleteBehavior.Cascade);

        // Category → Products: SetNull (products can be uncategorized)
        modelBuilder.Entity<Product>()
            .HasOne(p => p.Category)
            .WithMany(c => c.Products)
            .HasForeignKey(p => p.CategoryId)
            .OnDelete(DeleteBehavior.SetNull);

        // Product → OrderItems: Restrict (can't delete product with orders)
        modelBuilder.Entity<OrderItem>()
            .HasOne(i => i.Product)
            .WithMany(p => p.OrderItems)
            .HasForeignKey(i => i.ProductId)
            .OnDelete(DeleteBehavior.Restrict);

        // User → UserProfile: Cascade (profile meaningless without user)
        modelBuilder.Entity<UserProfile>()
            .HasOne(p => p.User)
            .WithOne(u => u.Profile)
            .HasForeignKey<UserProfile>(p => p.UserId)
            .OnDelete(DeleteBehavior.Cascade);
    }
}
```

---

## Decision Guide

```
Can children exist without the parent?
├── NO (OrderItem without Order, Comment without Post)
│   └── Use Cascade
│
├── YES, and FK can be null (Product without Category)
│   └── Use SetNull
│
└── YES, but FK is required
    └── Use Restrict (force explicit handling)

Are you worried about accidental cascading deletes?
├── YES → Use Restrict (safest)
└── NO  → Use Cascade (most convenient)
```

---

## EF Core Defaults

| Relationship                     | Default Behavior |
|---------------------------------|------------------|
| Required FK (non-nullable)       | `Cascade`       |
| Optional FK (nullable)           | `ClientSetNull`  |

```csharp
// Required FK → defaults to Cascade
public int CategoryId { get; set; }         // Cascade by default

// Optional FK → defaults to ClientSetNull
public int? CategoryId { get; set; }        // ClientSetNull by default
```

> Always set delete behavior **explicitly** to make your intentions clear.

---

## Summary

| Behavior     | Children When Parent Deleted | FK Nullable? | Use Case                           |
|-------------|------------------------------|--------------|-------------------------------------|
| `Cascade`    | Deleted automatically        | Either       | Parent owns children (Order→Items) |
| `Restrict`   | Deletion blocked             | Either       | Children are independent (Cat→Prod)|
| `SetNull`    | FK set to NULL               | Must be      | Optional relationship              |
| `NoAction`   | DB throws error              | Either       | Full manual control                |
