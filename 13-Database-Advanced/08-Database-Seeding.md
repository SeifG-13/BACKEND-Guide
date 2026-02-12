# Database Seeding

## What Is Database Seeding?

Database seeding is the process of **populating a database with initial data** — roles, categories, admin users, default settings, or test data. Seed data is inserted when the database is first created or when migrations run.

```
Empty Database:
  Users: []
  Roles: []
  Categories: []

After Seeding:
  Users: [{ "Admin", admin@app.com }]
  Roles: [{ "Admin" }, { "User" }, { "Manager" }]
  Categories: [{ "Electronics" }, { "Books" }, { "Clothing" }]
```

---

## Method 1: HasData (EF Core Model Seeding)

Built into EF Core — seed data is included in migrations:

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // Seed roles
    modelBuilder.Entity<Role>().HasData(
        new Role { Id = 1, Name = "Admin", NormalizedName = "ADMIN" },
        new Role { Id = 2, Name = "User", NormalizedName = "USER" },
        new Role { Id = 3, Name = "Manager", NormalizedName = "MANAGER" }
    );

    // Seed categories
    modelBuilder.Entity<Category>().HasData(
        new Category { Id = 1, Name = "Electronics", Slug = "electronics" },
        new Category { Id = 2, Name = "Books", Slug = "books" },
        new Category { Id = 3, Name = "Clothing", Slug = "clothing" },
        new Category { Id = 4, Name = "Home & Garden", Slug = "home-garden" }
    );

    // Seed settings
    modelBuilder.Entity<AppSetting>().HasData(
        new AppSetting { Id = 1, Key = "SiteName", Value = "My Store" },
        new AppSetting { Id = 2, Key = "MaxItemsPerPage", Value = "50" },
        new AppSetting { Id = 3, Key = "EnableRegistration", Value = "true" }
    );
}
```

### Important Rules for HasData

```
✓ Must specify the primary key (Id) — EF doesn't auto-generate for seeds
✓ Data is included in migrations (versioned and repeatable)
✓ Changing seed data creates a new migration
✓ Existing rows are updated if the PK matches
✗ Can't use navigation properties — must use foreign key IDs
✗ Can't call services or generate dynamic data
```

```csharp
// BAD — can't use navigation properties
modelBuilder.Entity<Product>().HasData(
    new Product
    {
        Id = 1,
        Name = "Laptop",
        Category = new Category { Id = 1, Name = "Electronics" }  // ✗ Won't work
    }
);

// GOOD — use foreign key
modelBuilder.Entity<Product>().HasData(
    new Product
    {
        Id = 1,
        Name = "Laptop",
        Price = 999.99m,
        CategoryId = 1    // ✓ Reference by FK
    }
);
```

---

## Method 2: Custom Seeder Service (Recommended)

More flexible — can use services, async methods, and conditional logic:

```csharp
public class DatabaseSeeder
{
    private readonly AppDbContext _context;
    private readonly UserManager<ApplicationUser>? _userManager;
    private readonly RoleManager<IdentityRole>? _roleManager;
    private readonly ILogger<DatabaseSeeder> _logger;

    public DatabaseSeeder(
        AppDbContext context,
        ILogger<DatabaseSeeder> logger,
        UserManager<ApplicationUser>? userManager = null,
        RoleManager<IdentityRole>? roleManager = null)
    {
        _context = context;
        _logger = logger;
        _userManager = userManager;
        _roleManager = roleManager;
    }

    public async Task SeedAsync()
    {
        await SeedRolesAsync();
        await SeedAdminUserAsync();
        await SeedCategoriesAsync();
        await SeedSampleProductsAsync();

        _logger.LogInformation("Database seeding completed");
    }

    private async Task SeedRolesAsync()
    {
        if (_roleManager is null) return;

        string[] roles = ["Admin", "User", "Manager"];

        foreach (var role in roles)
        {
            if (!await _roleManager.RoleExistsAsync(role))
            {
                await _roleManager.CreateAsync(new IdentityRole(role));
                _logger.LogInformation("Created role: {Role}", role);
            }
        }
    }

    private async Task SeedAdminUserAsync()
    {
        if (_userManager is null) return;

        const string adminEmail = "admin@myapp.com";

        if (await _userManager.FindByEmailAsync(adminEmail) is not null)
            return;  // Already exists

        var admin = new ApplicationUser
        {
            UserName = adminEmail,
            Email = adminEmail,
            FirstName = "System",
            LastName = "Admin",
            EmailConfirmed = true,
            IsActive = true
        };

        var result = await _userManager.CreateAsync(admin, "Admin@123456");

        if (result.Succeeded)
        {
            await _userManager.AddToRoleAsync(admin, "Admin");
            _logger.LogInformation("Created admin user: {Email}", adminEmail);
        }
    }

    private async Task SeedCategoriesAsync()
    {
        if (await _context.Categories.AnyAsync())
            return;  // Already seeded

        _context.Categories.AddRange(
            new Category { Name = "Electronics", Slug = "electronics" },
            new Category { Name = "Books", Slug = "books" },
            new Category { Name = "Clothing", Slug = "clothing" }
        );

        await _context.SaveChangesAsync();
        _logger.LogInformation("Seeded categories");
    }

    private async Task SeedSampleProductsAsync()
    {
        if (await _context.Products.AnyAsync())
            return;

        var electronics = await _context.Categories
            .FirstAsync(c => c.Slug == "electronics");

        _context.Products.AddRange(
            new Product
            {
                Name = "Laptop Pro",
                Price = 1299.99m,
                Description = "High-performance laptop",
                CategoryId = electronics.Id,
                StockQuantity = 50
            },
            new Product
            {
                Name = "Wireless Mouse",
                Price = 29.99m,
                Description = "Ergonomic wireless mouse",
                CategoryId = electronics.Id,
                StockQuantity = 200
            }
        );

        await _context.SaveChangesAsync();
        _logger.LogInformation("Seeded sample products");
    }
}
```

### Register and Run

```csharp
// Program.cs
builder.Services.AddScoped<DatabaseSeeder>();

var app = builder.Build();

// Seed on startup
using (var scope = app.Services.CreateScope())
{
    var seeder = scope.ServiceProvider.GetRequiredService<DatabaseSeeder>();
    await seeder.SeedAsync();
}

app.Run();
```

---

## Method 3: IHostedService Seeder

Run seeding as a hosted service (better for production):

```csharp
public class DatabaseSeederService : IHostedService
{
    private readonly IServiceScopeFactory _scopeFactory;
    private readonly ILogger<DatabaseSeederService> _logger;

    public DatabaseSeederService(
        IServiceScopeFactory scopeFactory,
        ILogger<DatabaseSeederService> logger)
    {
        _scopeFactory = scopeFactory;
        _logger = logger;
    }

    public async Task StartAsync(CancellationToken cancellationToken)
    {
        using var scope = _scopeFactory.CreateScope();

        var context = scope.ServiceProvider.GetRequiredService<AppDbContext>();

        // Apply pending migrations
        await context.Database.MigrateAsync(cancellationToken);

        // Seed data
        var seeder = scope.ServiceProvider.GetRequiredService<DatabaseSeeder>();
        await seeder.SeedAsync();
    }

    public Task StopAsync(CancellationToken cancellationToken)
        => Task.CompletedTask;
}

// Register
builder.Services.AddHostedService<DatabaseSeederService>();
```

---

## Environment-Specific Seeding

```csharp
public async Task SeedAsync()
{
    // Always seed required data
    await SeedRolesAsync();
    await SeedAdminUserAsync();
    await SeedCategoriesAsync();

    // Only seed test data in development
    if (_environment.IsDevelopment())
    {
        await SeedSampleProductsAsync();
        await SeedTestUsersAsync();
        await SeedFakeOrdersAsync();
    }
}
```

```csharp
// In Program.cs
using (var scope = app.Services.CreateScope())
{
    var seeder = scope.ServiceProvider.GetRequiredService<DatabaseSeeder>();
    await seeder.SeedAsync();

    if (app.Environment.IsDevelopment())
    {
        var devSeeder = scope.ServiceProvider.GetRequiredService<DevDataSeeder>();
        await devSeeder.SeedTestDataAsync();
    }
}
```

---

## Seeding from JSON Files

```csharp
private async Task SeedCountriesAsync()
{
    if (await _context.Countries.AnyAsync()) return;

    var json = await File.ReadAllTextAsync("SeedData/countries.json");
    var countries = JsonSerializer.Deserialize<List<Country>>(json)!;

    _context.Countries.AddRange(countries);
    await _context.SaveChangesAsync();
    _logger.LogInformation("Seeded {Count} countries", countries.Count);
}
```

```json
// SeedData/countries.json
[
    { "code": "US", "name": "United States" },
    { "code": "UK", "name": "United Kingdom" },
    { "code": "DE", "name": "Germany" },
    { "code": "FR", "name": "France" }
]
```

---

## Best Practices

```
✓ Always check if data already exists before seeding
✓ Use transactions for multi-step seeding
✓ Seed required data (roles, admin) in all environments
✓ Seed test data only in development
✓ Log what was seeded for debugging
✓ Make seeding idempotent (safe to run multiple times)

✗ Don't seed passwords in plain text
✗ Don't seed large datasets in production startup
✗ Don't rely on auto-generated IDs in HasData (specify them)
✗ Don't seed data that users should create themselves
```

---

## Comparison

| Method                  | Pros                                    | Cons                                    |
|------------------------|------------------------------------------|-----------------------------------------|
| HasData (EF Core)       | Versioned in migrations, repeatable     | No async, no services, requires PK      |
| Custom seeder service   | Flexible, uses DI, async, conditional   | Runs on every startup (need checks)     |
| IHostedService          | Clean startup, runs migrations too      | Slightly more setup                     |
| JSON files              | Easy to edit seed data                  | Need to keep files in sync              |

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Database seeding           | Populate initial/default data                    |
| `HasData()`               | EF Core model-based seeding (in migrations)       |
| Custom seeder              | Service class with conditional seeding logic      |
| Idempotent                 | Safe to run multiple times (check before insert) |
| Environment-specific       | Test data only in development                    |
| JSON seeding               | Load seed data from JSON files                   |
| IHostedService             | Seed on application startup                      |
| Always seed                | Roles, admin user, lookup tables                 |
| Dev only                   | Sample products, fake users, test orders         |
