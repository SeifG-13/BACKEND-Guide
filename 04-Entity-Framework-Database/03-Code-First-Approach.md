# Code-First Approach

## What Is Code-First?

Code-First means you write **C# classes first**, and EF Core generates the database schema from them. You define your domain model in code, and the database follows.

```
Code-First:    C# Classes  →  EF Core Migrations  →  Database Tables
Database-First: Database    →  Scaffold/Reverse     →  C# Classes
```

Code-First is the recommended approach for new projects because:
- Your code is the **single source of truth**
- Schema changes are **version-controlled** via migrations
- No need to manually manage SQL scripts
- Easy to test with in-memory databases

---

## Defining Entities

### Basic Entity

```csharp
public class Product
{
    public int Id { get; set; }                          // PK (convention)
    public string Name { get; set; } = string.Empty;     // NOT NULL
    public string? Description { get; set; }              // NULL allowed
    public decimal Price { get; set; }                    // decimal(18,2)
    public int StockQuantity { get; set; }
    public bool IsActive { get; set; } = true;
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
}
```

### Entity with Relationships

```csharp
public class Order
{
    public int Id { get; set; }
    public DateTime OrderDate { get; set; } = DateTime.UtcNow;
    public decimal TotalAmount { get; set; }
    public OrderStatus Status { get; set; } = OrderStatus.Pending;

    // Foreign key
    public int CustomerId { get; set; }

    // Navigation properties
    public Customer Customer { get; set; } = null!;
    public ICollection<OrderItem> Items { get; set; } = new List<OrderItem>();
}

public enum OrderStatus
{
    Pending,
    Processing,
    Shipped,
    Delivered,
    Cancelled
}
```

---

## Configuration Methods

### Method 1: Data Annotations (On the Entity)

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

[Table("Products")]
public class Product
{
    [Key]
    public int Id { get; set; }

    [Required]
    [MaxLength(200)]
    public string Name { get; set; } = string.Empty;

    [MaxLength(2000)]
    public string? Description { get; set; }

    [Column(TypeName = "decimal(18,2)")]
    [Range(0.01, 999999.99)]
    public decimal Price { get; set; }

    [Required]
    [MaxLength(50)]
    public string SKU { get; set; } = string.Empty;

    [ForeignKey(nameof(Category))]
    public int CategoryId { get; set; }

    public Category Category { get; set; } = null!;

    [NotMapped]  // Not stored in database
    public string DisplayName => $"{Name} (${Price})";
}
```

### Method 2: Fluent API (Separate Configuration — Recommended)

```csharp
public class ProductConfiguration : IEntityTypeConfiguration<Product>
{
    public void Configure(EntityTypeBuilder<Product> builder)
    {
        builder.ToTable("Products");
        builder.HasKey(p => p.Id);

        builder.Property(p => p.Name)
            .IsRequired()
            .HasMaxLength(200);

        builder.Property(p => p.Description)
            .HasMaxLength(2000);

        builder.Property(p => p.Price)
            .HasPrecision(18, 2);

        builder.Property(p => p.SKU)
            .IsRequired()
            .HasMaxLength(50);

        builder.HasIndex(p => p.SKU)
            .IsUnique();

        builder.Property(p => p.CreatedAt)
            .HasDefaultValueSql("GETUTCDATE()");

        builder.HasOne(p => p.Category)
            .WithMany(c => c.Products)
            .HasForeignKey(p => p.CategoryId)
            .OnDelete(DeleteBehavior.Restrict);

        builder.Ignore(p => p.DisplayName);  // Not mapped
    }
}
```

### Data Annotations vs Fluent API

| Feature                   | Data Annotations      | Fluent API          |
|--------------------------|----------------------|---------------------|
| Location                  | On entity class       | Separate config class|
| Readability               | Simple, inline        | More verbose         |
| Advanced features         | Limited               | Full control         |
| Composite keys            | No                    | Yes                  |
| Complex relationships     | Limited               | Full support         |
| Table splitting           | No                    | Yes                  |
| Separation of concerns    | Mixed                 | Clean separation     |
| **Recommendation**        |                       | **Preferred**        |

---

## Common Fluent API Configurations

### Property Configuration

```csharp
// Required field
builder.Property(p => p.Name).IsRequired();

// Max length
builder.Property(p => p.Name).HasMaxLength(200);

// Decimal precision
builder.Property(p => p.Price).HasPrecision(18, 2);

// Column name override
builder.Property(p => p.Name).HasColumnName("ProductName");

// Column type override
builder.Property(p => p.Price).HasColumnType("money");

// Default value
builder.Property(p => p.IsActive).HasDefaultValue(true);
builder.Property(p => p.CreatedAt).HasDefaultValueSql("GETUTCDATE()");

// Computed column
builder.Property(p => p.FullName)
    .HasComputedColumnSql("[FirstName] + ' ' + [LastName]");

// Value conversion
builder.Property(p => p.Status)
    .HasConversion<string>();  // Store enum as string

// Ignore a property
builder.Ignore(p => p.ComputedField);
```

### Index Configuration

```csharp
// Single column index
builder.HasIndex(p => p.Email).IsUnique();

// Composite index
builder.HasIndex(p => new { p.FirstName, p.LastName });

// Filtered index
builder.HasIndex(p => p.Email)
    .IsUnique()
    .HasFilter("[IsDeleted] = 0");  // Only active records

// Named index
builder.HasIndex(p => p.SKU)
    .IsUnique()
    .HasDatabaseName("IX_Products_SKU");
```

### Seeding Data

```csharp
public class CategoryConfiguration : IEntityTypeConfiguration<Category>
{
    public void Configure(EntityTypeBuilder<Category> builder)
    {
        builder.HasData(
            new Category { Id = 1, Name = "Electronics" },
            new Category { Id = 2, Name = "Clothing" },
            new Category { Id = 3, Name = "Books" },
            new Category { Id = 4, Name = "Food" }
        );
    }
}
```

---

## Workflow

```
1. Define/modify C# entity classes
              │
              ▼
2. Run: dotnet ef migrations add MigrationName
              │
              ▼
3. Review the generated migration file
              │
              ▼
4. Run: dotnet ef database update
              │
              ▼
5. Database schema is updated
```

---

## Summary

| Concept                           | Description                                    |
|----------------------------------|------------------------------------------------|
| Code-First                        | C# classes define the database schema          |
| Entity                            | C# class that maps to a database table         |
| Data Annotations                  | Attributes on properties (`[Required]`, etc.)  |
| Fluent API                        | Configuration in `IEntityTypeConfiguration`    |
| Convention                        | EF auto-detects PK, FK, types                  |
| `HasData()`                       | Seed initial data                              |
| `HasIndex().IsUnique()`           | Create unique/composite indexes                |
| `HasDefaultValueSql()`            | SQL-computed default values                    |
