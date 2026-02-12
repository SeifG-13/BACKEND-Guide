# DbContext & Connection Strings

## What Is DbContext?

`DbContext` is the **central class** in EF Core. It represents a session with the database and provides:
- **DbSet\<T\>** properties — each one maps to a database table
- **SaveChanges()** — writes all pending changes to the database
- **Change Tracking** — knows what's been added, modified, or deleted
- **Configuration** — relationships, constraints, and column mappings

```
Your Code  ←→  DbContext  ←→  Database
              (the bridge)
```

---

## Creating a DbContext

```csharp
public class AppDbContext : DbContext
{
    // Constructor: receives options (connection string, provider, etc.)
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    // DbSet = Table
    public DbSet<User> Users { get; set; }
    public DbSet<Product> Products { get; set; }
    public DbSet<Order> Orders { get; set; }
    public DbSet<OrderItem> OrderItems { get; set; }
    public DbSet<Category> Categories { get; set; }

    // Configure entities (Fluent API)
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);

        // Apply all configurations from this assembly
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
    }
}
```

---

## Connection Strings

### In appsettings.json

```json
{
    "ConnectionStrings": {
        "DefaultConnection": "Server=localhost;Database=MyStoreDb;Trusted_Connection=true;TrustServerCertificate=true",
        "ReadOnlyConnection": "Server=readonly-replica;Database=MyStoreDb;Trusted_Connection=true;TrustServerCertificate=true"
    }
}
```

### Environment-Specific Connection Strings

**appsettings.Development.json:**
```json
{
    "ConnectionStrings": {
        "DefaultConnection": "Server=localhost;Database=MyStoreDb_Dev;Trusted_Connection=true;TrustServerCertificate=true"
    }
}
```

**appsettings.Production.json:**
```json
{
    "ConnectionStrings": {
        "DefaultConnection": "Server=prod-server.database.windows.net;Database=MyStoreDb;User Id=admin;Password=STORED_IN_KEYVAULT;Encrypt=true"
    }
}
```

---

## Registering DbContext

### Basic Registration

```csharp
// Program.cs
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection")));
```

### With Advanced Options

```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
{
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection"),
        sqlOptions =>
        {
            sqlOptions.MigrationsAssembly("MyApp.Data");        // Migrations location
            sqlOptions.EnableRetryOnFailure(                     // Retry on transient errors
                maxRetryCount: 3,
                maxRetryDelay: TimeSpan.FromSeconds(10),
                errorNumbersToAdd: null);
            sqlOptions.CommandTimeout(60);                       // Query timeout in seconds
            sqlOptions.UseQuerySplittingBehavior(                // Split complex queries
                QuerySplittingBehavior.SplitQuery);
        });

    // Development-only settings
    if (builder.Environment.IsDevelopment())
    {
        options.EnableDetailedErrors();          // Detailed error messages
        options.EnableSensitiveDataLogging();     // Log parameter values
        options.LogTo(Console.WriteLine,          // Log SQL to console
            LogLevel.Information);
    }
});
```

---

## OnModelCreating (Fluent API Configuration)

### Inline Configuration

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // Table name
    modelBuilder.Entity<User>().ToTable("AppUsers");

    // Primary key
    modelBuilder.Entity<User>().HasKey(u => u.Id);

    // Property configuration
    modelBuilder.Entity<User>(entity =>
    {
        entity.Property(u => u.Name)
            .IsRequired()
            .HasMaxLength(100);

        entity.Property(u => u.Email)
            .IsRequired()
            .HasMaxLength(255);

        entity.HasIndex(u => u.Email)
            .IsUnique();

        entity.Property(u => u.Price)
            .HasPrecision(18, 2);
    });
}
```

### Separate Configuration Classes (Recommended)

```csharp
// Configurations/UserConfiguration.cs
public class UserConfiguration : IEntityTypeConfiguration<User>
{
    public void Configure(EntityTypeBuilder<User> builder)
    {
        builder.ToTable("Users");

        builder.HasKey(u => u.Id);

        builder.Property(u => u.Name)
            .IsRequired()
            .HasMaxLength(100);

        builder.Property(u => u.Email)
            .IsRequired()
            .HasMaxLength(255);

        builder.HasIndex(u => u.Email)
            .IsUnique();

        builder.Property(u => u.CreatedAt)
            .HasDefaultValueSql("GETUTCDATE()");
    }
}

// Configurations/ProductConfiguration.cs
public class ProductConfiguration : IEntityTypeConfiguration<Product>
{
    public void Configure(EntityTypeBuilder<Product> builder)
    {
        builder.ToTable("Products");

        builder.Property(p => p.Name)
            .IsRequired()
            .HasMaxLength(200);

        builder.Property(p => p.Price)
            .HasPrecision(18, 2);

        builder.Property(p => p.SKU)
            .IsRequired()
            .HasMaxLength(50);

        builder.HasIndex(p => p.SKU)
            .IsUnique();

        builder.HasOne(p => p.Category)
            .WithMany(c => c.Products)
            .HasForeignKey(p => p.CategoryId);
    }
}

// Auto-discover all configurations
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
}
```

---

## Overriding SaveChanges

Add automatic behavior when saving:

```csharp
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<User> Users { get; set; }
    public DbSet<Product> Products { get; set; }

    public override async Task<int> SaveChangesAsync(CancellationToken cancellationToken = default)
    {
        // Auto-set timestamps
        foreach (var entry in ChangeTracker.Entries<BaseEntity>())
        {
            switch (entry.State)
            {
                case EntityState.Added:
                    entry.Entity.CreatedAt = DateTime.UtcNow;
                    break;

                case EntityState.Modified:
                    entry.Entity.UpdatedAt = DateTime.UtcNow;
                    break;
            }
        }

        // Auto-set soft delete
        foreach (var entry in ChangeTracker.Entries<BaseEntity>()
            .Where(e => e.State == EntityState.Deleted))
        {
            entry.State = EntityState.Modified;
            entry.Entity.IsDeleted = true;
            entry.Entity.DeletedAt = DateTime.UtcNow;
        }

        return await base.SaveChangesAsync(cancellationToken);
    }
}
```

---

## DbContext Lifetime

DbContext is registered as **Scoped** by default — one instance per HTTP request:

```
Request 1 → DbContext instance A → disposed after response
Request 2 → DbContext instance B → disposed after response
Request 3 → DbContext instance C → disposed after response
```

```csharp
// Default: Scoped (one per request)
builder.Services.AddDbContext<AppDbContext>(options => ...);

// For background services: create your own scope
public class BackgroundJob : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;

    public BackgroundJob(IServiceScopeFactory scopeFactory)
        => _scopeFactory = scopeFactory;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var scope = _scopeFactory.CreateScope();
        var context = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        // Use context...
    }
}
```

---

## Multiple DbContexts

```csharp
// For read/write splitting or multiple databases
public class WriteDbContext : DbContext
{
    public WriteDbContext(DbContextOptions<WriteDbContext> options) : base(options) { }
    public DbSet<User> Users { get; set; }
}

public class ReadDbContext : DbContext
{
    public ReadDbContext(DbContextOptions<ReadDbContext> options) : base(options) { }
    public DbSet<User> Users { get; set; }
}

// Registration
builder.Services.AddDbContext<WriteDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("WriteConnection")));

builder.Services.AddDbContext<ReadDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("ReadConnection")));
```

---

## Summary

| Concept                    | Description                                         |
|---------------------------|-----------------------------------------------------|
| `DbContext`                | Session with the database                           |
| `DbSet<T>`                | Maps to a table, provides query/CRUD methods        |
| `OnModelCreating`          | Fluent API configuration entry point               |
| `IEntityTypeConfiguration` | Separate config class per entity (recommended)     |
| `SaveChangesAsync`         | Persist changes; can be overridden for auto-behavior|
| Connection string          | In `appsettings.json` under `ConnectionStrings`    |
| Lifetime                   | Scoped by default (one per HTTP request)           |
| `ApplyConfigurationsFromAssembly` | Auto-discover all config classes            |
