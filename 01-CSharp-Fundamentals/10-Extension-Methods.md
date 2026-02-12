# Extension Methods

## What Are Extension Methods?

Extension methods let you **add new methods to existing types** without modifying their source code, creating a derived class, or recompiling. They look and feel like instance methods but are defined as static methods in a static class.

```csharp
// Without extension method
string formatted = StringHelper.Capitalize("hello world");

// With extension method - reads naturally
string formatted = "hello world".Capitalize();
```

---

## How to Create Extension Methods

1. Create a **static class**
2. Create a **static method**
3. Use the **`this`** keyword on the first parameter

```csharp
public static class StringExtensions
{
    // 'this string value' makes this an extension method on string
    public static string Capitalize(this string value)
    {
        if (string.IsNullOrEmpty(value)) return value;
        return char.ToUpper(value[0]) + value[1..];
    }

    public static bool IsNullOrEmpty(this string? value)
        => string.IsNullOrEmpty(value);

    public static string Truncate(this string value, int maxLength)
        => value.Length <= maxLength ? value : value[..maxLength] + "...";

    public static string ToSlug(this string value)
        => value.ToLower()
               .Replace(" ", "-")
               .Replace("_", "-");
}

// Usage
"hello world".Capitalize();      // "Hello world"
"".IsNullOrEmpty();              // true
"A long string here".Truncate(10); // "A long str..."
"My Blog Post".ToSlug();         // "my-blog-post"
```

---

## Extension Methods for Common Types

### Collection Extensions

```csharp
public static class EnumerableExtensions
{
    public static bool IsNullOrEmpty<T>(this IEnumerable<T>? source)
        => source is null || !source.Any();

    public static IEnumerable<T> WhereNotNull<T>(this IEnumerable<T?> source) where T : class
        => source.Where(item => item is not null)!;

    public static IEnumerable<IEnumerable<T>> Batch<T>(this IEnumerable<T> source, int batchSize)
    {
        var batch = new List<T>(batchSize);
        foreach (var item in source)
        {
            batch.Add(item);
            if (batch.Count == batchSize)
            {
                yield return batch;
                batch = new List<T>(batchSize);
            }
        }
        if (batch.Count > 0)
            yield return batch;
    }

    public static string JoinWith<T>(this IEnumerable<T> source, string separator)
        => string.Join(separator, source);
}

// Usage
var names = new List<string> { "Ahmed", "Sara", "Omar" };
names.IsNullOrEmpty();                    // false
names.JoinWith(", ");                     // "Ahmed, Sara, Omar"

var items = Enumerable.Range(1, 100);
var batches = items.Batch(10);            // 10 batches of 10 items
```

### DateTime Extensions

```csharp
public static class DateTimeExtensions
{
    public static bool IsWeekend(this DateTime date)
        => date.DayOfWeek is DayOfWeek.Saturday or DayOfWeek.Sunday;

    public static bool IsWorkDay(this DateTime date)
        => !date.IsWeekend();

    public static DateTime StartOfDay(this DateTime date)
        => date.Date;

    public static DateTime EndOfDay(this DateTime date)
        => date.Date.AddDays(1).AddTicks(-1);

    public static string TimeAgo(this DateTime date)
    {
        var timeSpan = DateTime.UtcNow - date;
        return timeSpan switch
        {
            { TotalMinutes: < 1 }  => "just now",
            { TotalMinutes: < 60 } => $"{(int)timeSpan.TotalMinutes}m ago",
            { TotalHours: < 24 }   => $"{(int)timeSpan.TotalHours}h ago",
            { TotalDays: < 30 }    => $"{(int)timeSpan.TotalDays}d ago",
            { TotalDays: < 365 }   => $"{(int)(timeSpan.TotalDays / 30)}mo ago",
            _                      => $"{(int)(timeSpan.TotalDays / 365)}y ago"
        };
    }
}

// Usage
DateTime.Now.IsWeekend();     // true/false
DateTime.Now.StartOfDay();    // Today at 00:00:00
someDate.TimeAgo();           // "3h ago"
```

### Number Extensions

```csharp
public static class NumberExtensions
{
    public static bool IsBetween(this int value, int min, int max)
        => value >= min && value <= max;

    public static string ToFileSize(this long bytes) => bytes switch
    {
        < 1024          => $"{bytes} B",
        < 1024 * 1024   => $"{bytes / 1024.0:F1} KB",
        < 1024 * 1024 * 1024 => $"{bytes / (1024.0 * 1024):F1} MB",
        _               => $"{bytes / (1024.0 * 1024 * 1024):F1} GB"
    };

    public static string ToCurrency(this decimal amount, string currency = "USD")
        => currency switch
        {
            "USD" => $"${amount:N2}",
            "EUR" => $"\u20AC{amount:N2}",
            "EGP" => $"EGP {amount:N2}",
            _     => $"{amount:N2} {currency}"
        };
}

// Usage
42.IsBetween(1, 100);           // true
1048576L.ToFileSize();          // "1.0 MB"
29.99m.ToCurrency("USD");      // "$29.99"
```

---

## Extension Methods for Your Own Types

### Entity Extensions

```csharp
public static class UserExtensions
{
    public static string GetDisplayName(this User user)
        => user.Nickname ?? $"{user.FirstName} {user.LastName}";

    public static bool IsAdmin(this User user)
        => user.Roles.Any(r => r.Name == "Admin");

    public static UserDto ToDto(this User user) => new()
    {
        Id = user.Id,
        Name = user.GetDisplayName(),
        Email = user.Email,
        IsAdmin = user.IsAdmin()
    };
}

// Usage
var displayName = currentUser.GetDisplayName();
if (currentUser.IsAdmin()) { ... }
var dto = user.ToDto();
```

### Queryable Extensions

```csharp
public static class QueryableExtensions
{
    public static IQueryable<T> Paginate<T>(this IQueryable<T> query, int page, int pageSize)
        => query.Skip((page - 1) * pageSize).Take(pageSize);

    public static IQueryable<T> WhereIf<T>(
        this IQueryable<T> query,
        bool condition,
        Expression<Func<T, bool>> predicate)
        => condition ? query.Where(predicate) : query;

    public static IQueryable<T> OrderByField<T>(
        this IQueryable<T> query,
        string fieldName,
        bool descending = false)
    {
        var parameter = Expression.Parameter(typeof(T));
        var property = Expression.Property(parameter, fieldName);
        var lambda = Expression.Lambda<Func<T, object>>(
            Expression.Convert(property, typeof(object)), parameter);

        return descending ? query.OrderByDescending(lambda) : query.OrderBy(lambda);
    }
}

// Usage in a service
public async Task<PaginatedResult<Product>> GetProductsAsync(
    string? search, string? category, int page, int pageSize)
{
    var products = await _context.Products
        .WhereIf(!string.IsNullOrEmpty(search), p => p.Name.Contains(search!))
        .WhereIf(!string.IsNullOrEmpty(category), p => p.Category == category)
        .OrderByField("Name")
        .Paginate(page, pageSize)
        .ToListAsync();

    return new PaginatedResult<Product>(products, totalCount, page, pageSize);
}
```

---

## Extension Methods for Fluent APIs

```csharp
public static class ValidationExtensions
{
    public static ValidationBuilder<T> Validate<T>(this T obj)
        => new(obj);
}

public class ValidationBuilder<T>
{
    private readonly T _obj;
    private readonly List<string> _errors = new();

    public ValidationBuilder(T obj) => _obj = obj;

    public ValidationBuilder<T> NotNull(Func<T, object?> selector, string message)
    {
        if (selector(_obj) is null) _errors.Add(message);
        return this;
    }

    public ValidationBuilder<T> Must(Func<T, bool> predicate, string message)
    {
        if (!predicate(_obj)) _errors.Add(message);
        return this;
    }

    public (bool IsValid, List<string> Errors) Result()
        => (_errors.Count == 0, _errors);
}

// Usage - reads like a sentence
var (isValid, errors) = user
    .Validate()
    .NotNull(u => u.Name, "Name is required")
    .NotNull(u => u.Email, "Email is required")
    .Must(u => u.Age >= 18, "Must be 18 or older")
    .Result();
```

---

## Rules and Limitations

1. **Must be in a static class** — the class is just a container
2. **Must be a static method** — with `this` on the first parameter
3. **Cannot override existing methods** — instance methods take priority
4. **Cannot access private members** — only public API of the extended type
5. **The `this` parameter cannot be `null`** — unless you handle it

```csharp
// Null-safe extension method
public static class NullSafeExtensions
{
    public static string OrDefault(this string? value, string defaultValue = "")
        => value ?? defaultValue;

    public static T? FirstOrNull<T>(this IEnumerable<T> source, Func<T, bool> predicate) where T : struct
        => source.Where(predicate).Cast<T?>().FirstOrDefault();
}

string? name = null;
name.OrDefault("Unknown"); // "Unknown" - works even though name is null
```

---

## Summary

| Concept              | Example                                                |
|----------------------|--------------------------------------------------------|
| Definition           | `public static string Foo(this string s) => ...`      |
| Static class         | Required container for extension methods               |
| `this` keyword       | First parameter marks the extended type                |
| Chaining             | Return `this` type for fluent APIs                     |
| Generic extensions   | `this IEnumerable<T>` works for all collections        |
| Null safety          | Check for null in the method body                      |
| Priority             | Instance methods always win over extensions             |
| Namespace            | Must `using` the namespace containing the static class |
