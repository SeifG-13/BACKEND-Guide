# Migrations (Add, Update, Script, Rollback)

## What Are Migrations?

Migrations are **version-controlled schema changes** for your database. Each migration represents a set of changes (add table, add column, change type, etc.) that can be applied or reverted.

```
Migration 1: Create Users table
Migration 2: Create Products table
Migration 3: Add Email column to Users
Migration 4: Create Orders table with FK to Users
```

---

## Essential Commands

### CLI Commands (dotnet ef)

```bash
# Create a new migration
dotnet ef migrations add MigrationName

# Apply all pending migrations to the database
dotnet ef database update

# Revert to a specific migration
dotnet ef database update MigrationName

# Revert ALL migrations (empty database)
dotnet ef database update 0

# Remove the last migration (if not yet applied)
dotnet ef migrations remove

# List all migrations and their status
dotnet ef migrations list

# Generate SQL script (for production deployments)
dotnet ef migrations script

# Generate SQL from one migration to another
dotnet ef migrations script Migration1 Migration2

# Generate idempotent script (safe to run multiple times)
dotnet ef migrations script --idempotent

# Drop the database
dotnet ef database drop
```

### Package Manager Console (Visual Studio)

```powershell
Add-Migration MigrationName
Update-Database
Update-Database MigrationName
Remove-Migration
Get-Migration
Script-Migration
Script-Migration -Idempotent
Drop-Database
```

---

## Migration Workflow

### Step 1: Add a Migration

```bash
dotnet ef migrations add InitialCreate
```

This creates a migration file:

```
Migrations/
├── 20240115120000_InitialCreate.cs           ← Migration code
├── 20240115120000_InitialCreate.Designer.cs  ← Snapshot metadata
└── AppDbContextModelSnapshot.cs              ← Current model snapshot
```

### Step 2: Review the Migration

```csharp
// 20240115120000_InitialCreate.cs
public partial class InitialCreate : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        // Applied when migrating forward
        migrationBuilder.CreateTable(
            name: "Products",
            columns: table => new
            {
                Id = table.Column<int>(type: "int", nullable: false)
                    .Annotation("SqlServer:Identity", "1, 1"),
                Name = table.Column<string>(type: "nvarchar(200)", maxLength: 200, nullable: false),
                Price = table.Column<decimal>(type: "decimal(18,2)", precision: 18, scale: 2, nullable: false),
                IsActive = table.Column<bool>(type: "bit", nullable: false, defaultValue: true),
                CreatedAt = table.Column<DateTime>(type: "datetime2", nullable: false)
            },
            constraints: table =>
            {
                table.PrimaryKey("PK_Products", x => x.Id);
            });
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        // Applied when rolling back
        migrationBuilder.DropTable(name: "Products");
    }
}
```

### Step 3: Apply the Migration

```bash
dotnet ef database update
```

---

## Common Migration Scenarios

### Adding a New Entity

```csharp
// 1. Create the entity
public class Category
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
}

// 2. Add DbSet to context
public DbSet<Category> Categories { get; set; }

// 3. Create and apply migration
// dotnet ef migrations add AddCategoryTable
// dotnet ef database update
```

### Adding a Column

```csharp
// 1. Add property to entity
public class Product
{
    // ... existing properties
    public string? ImageUrl { get; set; }  // New column
}

// dotnet ef migrations add AddImageUrlToProducts
```

### Renaming a Column

```csharp
// Generated migration might drop and recreate instead of rename
// Manually edit the migration:
protected override void Up(MigrationBuilder migrationBuilder)
{
    migrationBuilder.RenameColumn(
        name: "ProductName",
        table: "Products",
        newName: "Name");
}
```

### Adding an Index

```csharp
// In Fluent API
builder.HasIndex(p => p.Email).IsUnique();

// dotnet ef migrations add AddUniqueEmailIndex
```

### Changing a Column Type

```csharp
// Change string to have max length
builder.Property(p => p.Name).HasMaxLength(200);

// dotnet ef migrations add ChangeNameMaxLength
```

---

## Rolling Back Migrations

### Revert to a Specific Migration

```bash
# Revert to "AddCategoryTable" (undoes everything after it)
dotnet ef database update AddCategoryTable

# Revert ALL migrations (empty database schema)
dotnet ef database update 0
```

### Remove Last Migration (Not Yet Applied)

```bash
# Only works if the last migration hasn't been applied to the database
dotnet ef migrations remove
```

---

## SQL Scripts for Production

Never run `dotnet ef database update` on production. Generate SQL scripts instead:

```bash
# Generate script for ALL migrations
dotnet ef migrations script -o migration.sql

# Idempotent script (safe to run multiple times)
dotnet ef migrations script --idempotent -o migration.sql

# Script from specific migration to latest
dotnet ef migrations script AddCategoryTable -o update.sql

# Script between two specific migrations
dotnet ef migrations script AddCategoryTable AddOrdersTable -o update.sql
```

### Idempotent Script Example

```sql
-- Auto-generated idempotent migration script
IF NOT EXISTS (SELECT * FROM [__EFMigrationsHistory]
    WHERE [MigrationId] = N'20240115120000_InitialCreate')
BEGIN
    CREATE TABLE [Products] (
        [Id] int NOT NULL IDENTITY,
        [Name] nvarchar(200) NOT NULL,
        [Price] decimal(18,2) NOT NULL,
        CONSTRAINT [PK_Products] PRIMARY KEY ([Id])
    );

    INSERT INTO [__EFMigrationsHistory] ([MigrationId], [ProductVersion])
    VALUES (N'20240115120000_InitialCreate', N'8.0.0');
END;
GO
```

---

## Custom Migration Operations

You can add raw SQL to migrations:

```csharp
protected override void Up(MigrationBuilder migrationBuilder)
{
    // Standard EF operation
    migrationBuilder.AddColumn<string>(
        name: "FullName",
        table: "Users",
        type: "nvarchar(200)",
        nullable: true);

    // Raw SQL for data migration
    migrationBuilder.Sql(
        "UPDATE Users SET FullName = FirstName + ' ' + LastName");

    // Create a stored procedure
    migrationBuilder.Sql(@"
        CREATE PROCEDURE GetActiveProducts
        AS
        BEGIN
            SELECT * FROM Products WHERE IsActive = 1
        END");

    // Create a view
    migrationBuilder.Sql(@"
        CREATE VIEW ActiveProductsView AS
        SELECT Id, Name, Price FROM Products WHERE IsActive = 1");
}
```

---

## Migration Best Practices

1. **Always review generated migrations** before applying
2. **Never edit applied migrations** — create a new one instead
3. **Use meaningful migration names** — `AddEmailToUsers` not `Update1`
4. **Use idempotent scripts** for production deployments
5. **Test migrations** on a copy of the production database first
6. **Don't delete migration files** — they're part of your schema history
7. **Commit migrations to source control** — they are code
8. **Keep migrations small** — one logical change per migration

---

## Summary

| Command                           | Purpose                                    |
|----------------------------------|--------------------------------------------|
| `migrations add Name`            | Create a new migration                     |
| `database update`                | Apply all pending migrations               |
| `database update Name`           | Revert/advance to a specific migration     |
| `database update 0`              | Revert all migrations                      |
| `migrations remove`              | Delete last unapplied migration            |
| `migrations list`                | List all migrations and status             |
| `migrations script`              | Generate SQL script                        |
| `migrations script --idempotent` | Safe-to-rerun SQL script                   |
| `database drop`                  | Delete the entire database                 |
