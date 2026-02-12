# SQL Injection Prevention

## What Is SQL Injection?

SQL injection occurs when an attacker inserts malicious SQL into a query through user input, allowing them to read, modify, or delete data.

```
User input:    ' OR 1=1 --
Query becomes: SELECT * FROM Users WHERE Email = '' OR 1=1 --' AND Password = '...'
Result:        Returns ALL users (authentication bypassed)
```

---

## How SQL Injection Works

```csharp
// ❌ VULNERABLE — string concatenation with user input
var query = $"SELECT * FROM Products WHERE Name = '{userInput}'";
await _context.Database.ExecuteSqlRawAsync(query);

// If userInput = "'; DROP TABLE Products; --"
// Query becomes: SELECT * FROM Products WHERE Name = ''; DROP TABLE Products; --'
// Result: Products table is DELETED
```

```csharp
// ❌ VULNERABLE — string interpolation in Raw SQL
var email = request.Email;
var sql = $"SELECT * FROM Users WHERE Email = '{email}' AND Password = '{password}'";

// If email = "admin@test.com' OR '1'='1' --"
// Returns all users, bypasses password check
```

---

## EF Core Prevents SQL Injection by Default

### LINQ Queries (Always Safe)

```csharp
// ✅ SAFE — EF Core uses parameterized queries automatically
var products = await _context.Products
    .Where(p => p.Name == userInput)          // Parameterized
    .Where(p => p.Price > minPrice)           // Parameterized
    .Where(p => p.Name.Contains(searchTerm))  // Parameterized
    .ToListAsync();

// Generated SQL:
// SELECT * FROM Products
// WHERE Name = @p0 AND Price > @p1 AND Name LIKE '%' + @p2 + '%'
// Parameters: @p0='userInput', @p1=100, @p2='searchTerm'
```

### FromSqlInterpolated (Safe)

```csharp
// ✅ SAFE — interpolated values become SQL parameters
var products = await _context.Products
    .FromSqlInterpolated(
        $"SELECT * FROM Products WHERE Name = {userInput} AND Price > {minPrice}")
    .ToListAsync();

// Generated SQL:
// SELECT * FROM Products WHERE Name = @p0 AND Price > @p1
// The values are parameterized, NOT concatenated
```

### FromSqlRaw with Parameters (Safe)

```csharp
// ✅ SAFE — explicit parameters
var products = await _context.Products
    .FromSqlRaw(
        "SELECT * FROM Products WHERE Name = {0} AND CategoryId = {1}",
        userInput, categoryId)
    .ToListAsync();

// ✅ SAFE — SqlParameter objects
var nameParam = new SqlParameter("@name", userInput);
var products = await _context.Products
    .FromSqlRaw("SELECT * FROM Products WHERE Name = @name", nameParam)
    .ToListAsync();
```

---

## Dangerous Patterns to Avoid

```csharp
// ❌ NEVER concatenate user input into SQL strings
var sql = "SELECT * FROM Products WHERE Name = '" + userInput + "'";
var sql = $"SELECT * FROM Products WHERE Name = '{userInput}'";
var sql = string.Format("SELECT * FROM Products WHERE Name = '{0}'", userInput);

// ❌ NEVER use string concatenation with ExecuteSqlRaw
await _context.Database.ExecuteSqlRawAsync(
    $"DELETE FROM Products WHERE Id = {id}");   // VULNERABLE!

// ✅ Use ExecuteSqlInterpolated instead
await _context.Database.ExecuteSqlInterpolatedAsync(
    $"DELETE FROM Products WHERE Id = {id}");   // SAFE — parameterized
```

### The Key Difference

```csharp
// FromSqlRaw + string interpolation = VULNERABLE
var sql = $"SELECT * FROM Products WHERE Name = '{userInput}'";
_context.Products.FromSqlRaw(sql);                    // ❌ Pre-built string, no params

// FromSqlInterpolated = SAFE
_context.Products.FromSqlInterpolated(
    $"SELECT * FROM Products WHERE Name = {userInput}"); // ✅ Interpolation creates params
```

---

## Dynamic Queries (Safe Patterns)

### Dynamic WHERE Clauses

```csharp
// ✅ SAFE — build LINQ dynamically
public async Task<List<ProductDto>> SearchAsync(ProductFilter filter)
{
    var query = _context.Products.AsQueryable();

    if (!string.IsNullOrEmpty(filter.Name))
        query = query.Where(p => p.Name.Contains(filter.Name));   // Parameterized

    if (filter.MinPrice.HasValue)
        query = query.Where(p => p.Price >= filter.MinPrice.Value);

    if (filter.CategoryId.HasValue)
        query = query.Where(p => p.CategoryId == filter.CategoryId.Value);

    return await query.Select(p => new ProductDto(p.Id, p.Name, p.Price)).ToListAsync();
}
```

### Dynamic ORDER BY

```csharp
// ❌ VULNERABLE — user controls SQL directly
var sql = $"SELECT * FROM Products ORDER BY {sortColumn}";

// ✅ SAFE — whitelist allowed column names
public async Task<List<Product>> GetSortedAsync(string sortBy, bool descending)
{
    var query = _context.Products.AsQueryable();

    query = sortBy.ToLower() switch
    {
        "name" => descending ? query.OrderByDescending(p => p.Name)
                             : query.OrderBy(p => p.Name),
        "price" => descending ? query.OrderByDescending(p => p.Price)
                              : query.OrderBy(p => p.Price),
        "created" => descending ? query.OrderByDescending(p => p.CreatedAt)
                                : query.OrderBy(p => p.CreatedAt),
        _ => query.OrderBy(p => p.Id)  // Default safe fallback
    };

    return await query.ToListAsync();
}
```

---

## Stored Procedures (Safe)

```csharp
// ✅ SAFE — parameters are always parameterized
var products = await _context.Products
    .FromSqlInterpolated(
        $"EXEC GetProductsByCategory @CategoryId = {categoryId}")
    .ToListAsync();

// ✅ SAFE — explicit SqlParameter
var param = new SqlParameter("@CategoryId", categoryId);
var products = await _context.Products
    .FromSqlRaw("EXEC GetProductsByCategory @CategoryId", param)
    .ToListAsync();
```

---

## Dapper (Safe Usage)

```csharp
// ✅ SAFE — Dapper parameterizes @ parameters
using var connection = new SqlConnection(connectionString);

var products = await connection.QueryAsync<Product>(
    "SELECT * FROM Products WHERE Name = @Name AND Price > @MinPrice",
    new { Name = userInput, MinPrice = minPrice });

// ❌ VULNERABLE — string concatenation
var products = await connection.QueryAsync<Product>(
    $"SELECT * FROM Products WHERE Name = '{userInput}'");
```

---

## Quick Reference

| Pattern                          | Safe? | Why                              |
|---------------------------------|-------|----------------------------------|
| LINQ `.Where(p => p.X == val)`  | ✅    | Always parameterized             |
| `FromSqlInterpolated($"...")`   | ✅    | Interpolation → parameters       |
| `FromSqlRaw("...", param)`      | ✅    | Explicit parameters              |
| `FromSqlRaw($"...{val}...")`    | ❌    | Pre-built string, no params      |
| `$"SELECT...'{val}'..."`        | ❌    | String concatenation             |
| Dapper `@param`                 | ✅    | Named parameters                 |
| Dynamic LINQ                    | ✅    | Parameterized by EF Core         |
| Whitelist sort columns          | ✅    | No user SQL injection possible   |

---

## Summary

| Rule                                    | Description                                |
|----------------------------------------|--------------------------------------------|
| Use LINQ queries                        | Always safe, always parameterized         |
| Use `FromSqlInterpolated`              | Safe interpolation to parameters          |
| Never concatenate user input into SQL   | The #1 cause of SQL injection             |
| Whitelist dynamic columns               | Don't let users control SQL structure     |
| Use parameterized stored procedures     | Pass `SqlParameter` objects               |
| EF Core protects you by default         | Stay with LINQ when possible              |
