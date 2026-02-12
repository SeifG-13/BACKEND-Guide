# Nullable Reference Types

## The Problem: NullReferenceException

`NullReferenceException` is one of the most common runtime errors in C#. Before nullable reference types, any reference type could be `null` and the compiler wouldn't warn you.

```csharp
// Before nullable reference types - no warnings, crashes at runtime
string name = GetUserName(); // Could return null
int length = name.Length;    // 💥 NullReferenceException if name is null
```

---

## What Are Nullable Reference Types?

Introduced in **C# 8**, nullable reference types (NRTs) add **compile-time null safety** to reference types. When enabled, the compiler distinguishes between:

- `string` — **non-nullable**: should never be null
- `string?` — **nullable**: can be null

```csharp
string name = "Ahmed";    // Non-nullable: guaranteed to have a value
string? nickname = null;  // Nullable: might be null, compiler knows this
```

---

## Enabling Nullable Reference Types

### Project-Wide (Recommended)

In your `.csproj` file:
```xml
<PropertyGroup>
    <Nullable>enable</Nullable>
</PropertyGroup>
```

> **Note:** All new .NET 6+ projects have this enabled by default.

### Per-File

```csharp
#nullable enable   // Enable for this file
#nullable disable  // Disable for this file
#nullable restore  // Restore to project setting
```

---

## How It Works

### Non-Nullable Reference Types

When NRTs are enabled, reference types are non-nullable by default:

```csharp
public class UserService
{
    // ⚠️ Warning: 'name' is non-nullable but assigned null
    string name = null;

    // ⚠️ Warning: non-nullable property not initialized
    public string Email { get; set; }

    // ✅ No warning: properly initialized
    public string Name { get; set; } = string.Empty;

    // ✅ No warning: initialized in constructor
    public string Department { get; set; }

    public UserService(string department)
    {
        Department = department;
    }
}
```

### Nullable Reference Types

Use `?` to explicitly mark a reference type as nullable:

```csharp
public class User
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;       // Required
    public string Email { get; set; } = string.Empty;      // Required
    public string? PhoneNumber { get; set; }                // Optional
    public string? Bio { get; set; }                        // Optional
    public Address? ShippingAddress { get; set; }           // Optional
}
```

---

## Compiler Warnings

The compiler tracks null state and warns you:

```csharp
public void ProcessUser(User user)
{
    string? phone = user.PhoneNumber;

    // ⚠️ Warning CS8602: Dereference of a possibly null reference
    int length = phone.Length;

    // ✅ Safe: null check first
    if (phone != null)
    {
        int safeLength = phone.Length;  // No warning
    }

    // ✅ Safe: null-conditional operator
    int? length2 = phone?.Length;

    // ✅ Safe: pattern matching
    if (phone is string validPhone)
    {
        Console.WriteLine(validPhone.Length);
    }
}
```

---

## Null Operators

### Null-Conditional Operator (`?.`)
```csharp
string? name = user?.Profile?.DisplayName;
int? count = orders?.Count;
string? first = items?.FirstOrDefault()?.Name;
```

### Null-Coalescing Operator (`??`)
```csharp
string displayName = user.Nickname ?? user.Name ?? "Anonymous";
int pageSize = requestedSize ?? 10;
List<Order> orders = user.Orders ?? new List<Order>();
```

### Null-Coalescing Assignment (`??=`)
```csharp
// Assign only if the variable is null
_cache ??= new Dictionary<string, object>();
user.Bio ??= "No bio provided";
```

### Null-Forgiving Operator (`!`)
```csharp
// Tell the compiler "I know this isn't null" - use sparingly!
string name = GetPossiblyNullName()!;

// Common legitimate use: after your own null check via different means
var user = _context.Users.Find(id);
if (user == null) throw new NotFoundException();
ProcessUser(user!); // You've already checked
```

> **Warning:** The `!` operator suppresses warnings but does NOT prevent runtime exceptions. Use it only when you're absolutely sure the value isn't null.

---

## Handling Nulls Safely

### Method Parameters

```csharp
// Non-nullable parameter - caller must provide a value
public User CreateUser(string name, string email)
{
    return new User { Name = name, Email = email };
}

// Nullable parameter - caller can pass null
public IEnumerable<User> SearchUsers(string? nameFilter, string? emailFilter)
{
    var query = _context.Users.AsQueryable();

    if (nameFilter is not null)
        query = query.Where(u => u.Name.Contains(nameFilter));

    if (emailFilter is not null)
        query = query.Where(u => u.Email.Contains(emailFilter));

    return query.ToList();
}
```

### Return Types

```csharp
// Non-nullable return - always returns a value or throws
public User GetUserById(int id)
{
    return _context.Users.Find(id)
        ?? throw new NotFoundException($"User {id} not found");
}

// Nullable return - might return null
public User? FindUserByEmail(string email)
{
    return _context.Users.FirstOrDefault(u => u.Email == email);
}
```

### Guard Clauses

```csharp
public void UpdateUser(string name, string? bio)
{
    // For non-nullable params: guard against null (defensive)
    ArgumentNullException.ThrowIfNull(name);

    // Or classic guard clause
    if (string.IsNullOrWhiteSpace(name))
        throw new ArgumentException("Name cannot be empty", nameof(name));

    // For nullable params: handle gracefully
    var sanitizedBio = bio?.Trim() ?? string.Empty;
}
```

---

## Nullable with Generics

```csharp
// T is non-nullable by default when NRTs are enabled
public class Repository<T> where T : class
{
    public T? FindById(int id) { ... }        // May return null
    public T GetById(int id) { ... }          // Never returns null (throws if not found)
    public IEnumerable<T> GetAll() { ... }    // Never returns null (may be empty)
}

// Constraining to non-null
public T EnsureNotNull<T>(T? value, string paramName) where T : class
{
    return value ?? throw new ArgumentNullException(paramName);
}
```

---

## Nullable Annotations Attributes

Use these attributes from `System.Diagnostics.CodeAnalysis` for advanced scenarios:

```csharp
using System.Diagnostics.CodeAnalysis;

public class StringHelper
{
    // Tells compiler: if method returns true, 'value' is not null
    public static bool IsNotEmpty([NotNullWhen(true)] string? value)
    {
        return !string.IsNullOrEmpty(value);
    }

    // Tells compiler: output is not null when method returns
    public static void EnsureNotNull([NotNull] string? value)
    {
        if (value is null) throw new ArgumentNullException(nameof(value));
    }

    // Tells compiler: return value has same nullability as input
    [return: NotNullIfNotNull(nameof(input))]
    public static string? Sanitize(string? input)
    {
        return input?.Trim().ToLower();
    }
}

// Usage
string? name = GetName();
if (StringHelper.IsNotEmpty(name))
{
    // No warning! Compiler knows name is not null here
    Console.WriteLine(name.Length);
}
```

---

## Real-World Entity Example

```csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;           // Required
    public string? Description { get; set; }                    // Optional
    public decimal Price { get; set; }                          // Value type (never null)
    public decimal? DiscountPrice { get; set; }                 // Nullable value type
    public string SKU { get; set; } = string.Empty;            // Required
    public string? ImageUrl { get; set; }                       // Optional
    public Category Category { get; set; } = null!;            // Required nav property
    public Brand? Brand { get; set; }                           // Optional nav property
    public ICollection<Tag> Tags { get; set; } = new List<Tag>(); // Never null, may be empty
}
```

---

## Summary

| Concept                     | Syntax / Example                                |
|-----------------------------|------------------------------------------------|
| Non-nullable                | `string name`                                  |
| Nullable                    | `string? name`                                 |
| Null-conditional            | `obj?.Property`                                |
| Null-coalescing             | `value ?? default`                             |
| Null-coalescing assignment  | `value ??= fallback`                           |
| Null-forgiving              | `value!` (use sparingly)                       |
| Enable project-wide         | `<Nullable>enable</Nullable>` in .csproj       |
| NotNullWhen                 | `[NotNullWhen(true)] string? value`            |
