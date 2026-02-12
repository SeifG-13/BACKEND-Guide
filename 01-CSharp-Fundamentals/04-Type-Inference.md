# Type Inference (var, target-typed new)

## What Is Type Inference?

Type inference lets the compiler **figure out the type** for you, so you don't have to write it explicitly. The variable is still strongly typed — you just don't spell it out.

```csharp
// Explicit typing
Dictionary<string, List<int>> scores = new Dictionary<string, List<int>>();

// Type inference - same thing, less noise
var scores = new Dictionary<string, List<int>>();
```

---

## `var` Keyword

### How It Works

`var` tells the compiler: "figure out the type from the right-hand side."

```csharp
var name = "Ahmed";                    // string
var age = 25;                          // int
var price = 19.99m;                    // decimal
var isActive = true;                   // bool
var items = new List<string>();        // List<string>
var user = new User();                 // User
var now = DateTime.UtcNow;            // DateTime
```

The compiler resolves `var` at **compile time** — it is NOT dynamic typing.

```csharp
var number = 42;
// number = "hello";  // ❌ Compile error: cannot convert string to int
```

### When `var` Is Required

LINQ anonymous types can only be used with `var`:

```csharp
var result = from u in users
             select new { u.Name, u.Email, NameLength = u.Name.Length };

// Each item in result has type: anonymous { string Name, string Email, int NameLength }
// You can't write this type explicitly — var is required
```

### When `var` Cannot Be Used

```csharp
// ❌ Cannot use var without initialization
var name;           // Error: must be initialized
var value = null;   // Error: can't infer type from null

// ✅ Fix: be explicit or cast
string? name = null;
var value = (string?)null;

// ❌ Cannot use var for method parameters or return types
public var GetName() { ... }        // Error
public void SetName(var name) { ... } // Error

// ❌ Cannot use var for fields
public class MyClass
{
    var name = "test"; // Error - must use explicit type for fields
}
```

---

## Target-Typed `new` Expressions (C# 9)

### How It Works

When the **target type** is known (from declaration, parameter, return, etc.), you can omit the type from `new`:

```csharp
// Traditional
List<string> names = new List<string>();
Dictionary<int, User> cache = new Dictionary<int, User>();

// Target-typed new - type is inferred from the left side
List<string> names = new();
Dictionary<int, User> cache = new();
```

### Where Target-Typed `new` Works

```csharp
// 1. Variable declarations
List<Order> orders = new();
StringBuilder sb = new();
HttpClient client = new();

// 2. Field/property initialization
public class OrderService
{
    private readonly List<Order> _orders = new();
    private readonly Dictionary<string, int> _cache = new();
    public List<string> Errors { get; set; } = new();
}

// 3. Constructor parameters / method arguments
public void Process(List<int> numbers) { }
Process(new() { 1, 2, 3 });  // Inferred as List<int>

// 4. Return statements
public List<User> GetEmptyList()
{
    return new();  // Inferred as List<User>
}

// 5. Ternary expressions
bool condition = true;
StringBuilder result = condition ? new() : new();

// 6. With constructor arguments
Point origin = new(0, 0);           // new Point(0, 0)
User admin = new("Admin", "admin@site.com"); // new User("Admin", "admin@site.com")
```

---

## `var` vs Target-Typed `new`

They solve the same problem (reducing redundancy) but from **opposite sides**:

```csharp
// Redundant - type name appears twice
Dictionary<string, List<int>> data = new Dictionary<string, List<int>>();

// Using var - type on the RIGHT, inferred on the left
var data = new Dictionary<string, List<int>>();

// Using target-typed new - type on the LEFT, inferred on the right
Dictionary<string, List<int>> data = new();
```

### Which to Choose?

| Scenario                          | Preferred      | Example                                |
|-----------------------------------|----------------|----------------------------------------|
| Type is obvious from `new`        | `var`          | `var list = new List<string>();`       |
| Field/property declaration        | Target `new()` | `private List<int> _items = new();`    |
| Type is not obvious               | Explicit       | `UserResponse result = GetUser();`     |
| Anonymous types / LINQ            | `var`          | `var x = new { Name = "A" };`         |
| Long type names                   | Either         | Your preference                        |

---

## Type Inference with Collections (C# 12)

Collection expressions provide even more concise syntax:

```csharp
// Traditional
List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };
int[] array = new int[] { 1, 2, 3 };
Span<int> span = stackalloc int[] { 1, 2, 3 };

// Collection expressions (C# 12)
List<int> numbers = [1, 2, 3, 4, 5];
int[] array = [1, 2, 3];
Span<int> span = [1, 2, 3];

// Spread operator
int[] first = [1, 2, 3];
int[] second = [4, 5, 6];
int[] combined = [..first, ..second]; // [1, 2, 3, 4, 5, 6]
```

---

## Practical Examples

### Entity Configuration
```csharp
public class AppDbContext : DbContext
{
    // Target-typed new for field initialization
    private readonly List<string> _pendingMigrations = new();

    public DbSet<User> Users { get; set; } = null!;
    public DbSet<Order> Orders { get; set; } = null!;
}
```

### Service Methods
```csharp
public class ProductService
{
    public async Task<ApiResponse<ProductDto>> GetProductAsync(int id)
    {
        var product = await _repository.GetByIdAsync(id);

        if (product is null)
        {
            // Target-typed new for return
            return new(default, false, "Product not found");
        }

        var dto = _mapper.Map<ProductDto>(product);
        return new(dto, true, null);
    }
}
```

### Builder Pattern
```csharp
// var shines with fluent APIs
var query = _context.Users
    .Where(u => u.IsActive)
    .OrderBy(u => u.Name)
    .Select(u => new { u.Id, u.Name, u.Email })
    .ToList();
```

---

## Summary

| Feature              | Syntax                                       | Introduced |
|----------------------|----------------------------------------------|------------|
| `var`                | `var x = new List<int>();`                   | C# 3       |
| Target-typed `new`   | `List<int> x = new();`                       | C# 9       |
| Collection expr      | `List<int> x = [1, 2, 3];`                  | C# 12      |
| Global type alias    | `using Scores = Dictionary<string, int>;`    | C# 12      |

**Rule of thumb:** Eliminate redundancy. Write the type name **once** — either on the left or the right, not both.
