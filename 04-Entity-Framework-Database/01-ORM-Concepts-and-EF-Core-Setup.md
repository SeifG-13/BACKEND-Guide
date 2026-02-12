# ORM Concepts & EF Core Setup

## What Is an ORM?

ORM (Object-Relational Mapping) is a technique that maps **database tables to C# classes** and **SQL queries to LINQ methods**. Instead of writing raw SQL, you work with objects.

```
Without ORM (raw SQL):
  "SELECT * FROM Users WHERE Id = 42"  →  manually map to User object

With ORM (EF Core):
  _context.Users.Find(42)  →  returns a User object automatically
```

```
Database Table          C# Class
─────────────────       ─────────────────
Products                public class Product
├── Id (int)            ├── int Id
├── Name (nvarchar)     ├── string Name
├── Price (decimal)     ├── decimal Price
└── CategoryId (int)    └── int CategoryId
                        └── Category Category  ← Navigation property
```

---

## Why Entity Framework Core?

EF Core is Microsoft's official ORM for .NET. Benefits:

- **No raw SQL** — write C# instead of SQL
- **Database-agnostic** — switch between SQL Server, PostgreSQL, SQLite with minimal changes
- **Migrations** — version control your database schema
- **LINQ queries** — type-safe, IntelliSense-supported queries
- **Change tracking** — automatically tracks modifications to objects
- **Lazy/eager loading** — control when related data is loaded

---

## Installation

```bash
# Core EF package (always needed)
dotnet add package Microsoft.EntityFrameworkCore

# Database provider (choose ONE):
dotnet add package Microsoft.EntityFrameworkCore.SqlServer      # SQL Server
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL         # PostgreSQL
dotnet add package Microsoft.EntityFrameworkCore.Sqlite          # SQLite
dotnet add package Pomelo.EntityFrameworkCore.MySql              # MySQL
dotnet add package Microsoft.EntityFrameworkCore.InMemory        # In-memory (testing)

# Tools for migrations
dotnet add package Microsoft.EntityFrameworkCore.Tools           # PMC commands
dotnet add package Microsoft.EntityFrameworkCore.Design          # CLI commands

# Install CLI tool globally (one time)
dotnet tool install --global dotnet-ef
```

---

## Basic Setup

### 1. Define Your Entity

```csharp
public class Product
{
    public int Id { get; set; }                          // Primary key (by convention)
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string? Description { get; set; }
    public bool IsActive { get; set; } = true;
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
}
```

### 2. Create the DbContext

```csharp
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<Product> Products { get; set; }
    public DbSet<User> Users { get; set; }
    public DbSet<Order> Orders { get; set; }
}
```

### 3. Configure in Program.cs

```csharp
// appsettings.json
{
    "ConnectionStrings": {
        "DefaultConnection": "Server=localhost;Database=MyStoreDb;Trusted_Connection=true;TrustServerCertificate=true"
    }
}

// Program.cs
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));
```

### 4. Create & Apply Migration

```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
```

---

## Connection Strings by Provider

### SQL Server
```json
"Server=localhost;Database=MyDb;Trusted_Connection=true;TrustServerCertificate=true"
"Server=localhost,1433;Database=MyDb;User Id=sa;Password=YourPassword;TrustServerCertificate=true"
```

### PostgreSQL
```json
"Host=localhost;Port=5432;Database=MyDb;Username=postgres;Password=YourPassword"
```

### SQLite
```json
"Data Source=myapp.db"
```

### MySQL
```json
"Server=localhost;Port=3306;Database=MyDb;User=root;Password=YourPassword"
```

---

## Provider Configuration

```csharp
// SQL Server
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(connectionString));

// PostgreSQL
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseNpgsql(connectionString));

// SQLite
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlite(connectionString));

// In-Memory (testing)
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseInMemoryDatabase("TestDb"));

// With additional configuration
builder.Services.AddDbContext<AppDbContext>(options =>
{
    options.UseSqlServer(connectionString, sqlOptions =>
    {
        sqlOptions.MigrationsAssembly("MyApp.Data");
        sqlOptions.EnableRetryOnFailure(maxRetryCount: 3);
        sqlOptions.CommandTimeout(30);
    });

    // Development: enable detailed errors and sensitive data logging
    if (builder.Environment.IsDevelopment())
    {
        options.EnableDetailedErrors();
        options.EnableSensitiveDataLogging();
    }
});
```

---

## EF Core Conventions

EF Core follows conventions to reduce configuration:

| Convention                          | What It Does                              |
|-------------------------------------|-------------------------------------------|
| Property named `Id` or `ClassNameId` | Becomes the primary key                  |
| `int` / `long` / `Guid` Id         | Auto-increment (int/long) or generated   |
| `string` property                   | Maps to `nvarchar(max)`                  |
| `decimal` property                  | Maps to `decimal(18,2)`                  |
| `bool` property                     | Maps to `bit`                            |
| `DateTime` property                 | Maps to `datetime2`                      |
| `string?` (nullable)               | Column allows NULL                        |
| `string` (non-nullable)            | Column is NOT NULL                        |
| Property named `ClassNameId`        | Becomes a foreign key                    |
| `DbSet<T>` name                    | Becomes the table name                    |

```csharp
public class Product
{
    public int Id { get; set; }             // PK, auto-increment
    public string Name { get; set; }        // nvarchar(max), NOT NULL
    public string? Description { get; set; } // nvarchar(max), NULL allowed
    public decimal Price { get; set; }       // decimal(18,2)
    public int CategoryId { get; set; }      // FK to Categories table
    public Category Category { get; set; }   // Navigation property
}
```

---

## Basic CRUD Operations

```csharp
public class ProductService
{
    private readonly AppDbContext _context;

    public ProductService(AppDbContext context) => _context = context;

    // CREATE
    public async Task<Product> CreateAsync(Product product)
    {
        _context.Products.Add(product);
        await _context.SaveChangesAsync();
        return product; // Id is now populated
    }

    // READ (single)
    public async Task<Product?> GetByIdAsync(int id)
    {
        return await _context.Products.FindAsync(id);
    }

    // READ (all)
    public async Task<List<Product>> GetAllAsync()
    {
        return await _context.Products.ToListAsync();
    }

    // READ (filtered)
    public async Task<List<Product>> GetActiveAsync()
    {
        return await _context.Products
            .Where(p => p.IsActive)
            .OrderBy(p => p.Name)
            .ToListAsync();
    }

    // UPDATE
    public async Task UpdateAsync(Product product)
    {
        _context.Products.Update(product);
        await _context.SaveChangesAsync();
    }

    // DELETE
    public async Task DeleteAsync(int id)
    {
        var product = await _context.Products.FindAsync(id);
        if (product is not null)
        {
            _context.Products.Remove(product);
            await _context.SaveChangesAsync();
        }
    }
}
```

---

## Summary

| Concept              | Description                                          |
|---------------------|------------------------------------------------------|
| ORM                  | Maps database tables to C# classes                   |
| EF Core              | Microsoft's official ORM for .NET                    |
| DbContext            | Represents a session with the database               |
| DbSet\<T\>          | Represents a table in the database                   |
| Migration            | Version-controlled schema change                     |
| Convention           | EF Core auto-detects PK, FK, column types            |
| Provider             | Pluggable database support (SQL Server, PostgreSQL)  |
| `SaveChangesAsync()` | Persists all tracked changes to the database        |
