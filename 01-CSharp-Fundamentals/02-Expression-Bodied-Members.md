# Expression Bodied Members

## What Are Expression Bodied Members?

Expression bodied members use the `=>` (fat arrow) syntax to write **concise, single-expression** implementations for methods, properties, constructors, and more.

Instead of writing a full block body `{ return ...; }`, you write `=> expression;`

```csharp
// Traditional block body
public string GetFullName()
{
    return $"{FirstName} {LastName}";
}

// Expression bodied - same thing, cleaner
public string GetFullName() => $"{FirstName} {LastName}";
```

---

## Where Can You Use Expression Bodies?

### 1. Methods

```csharp
public class MathHelper
{
    // Expression bodied methods
    public static int Square(int x) => x * x;
    public static double CircleArea(double radius) => Math.PI * radius * radius;
    public static bool IsEven(int number) => number % 2 == 0;
    public static string Greet(string name) => $"Hello, {name}!";

    // Works with void methods too (expression must be a statement)
    public void Log(string message) => Console.WriteLine($"[{DateTime.Now}] {message}");
}
```

### 2. Read-Only Properties (Getters)

```csharp
public class Circle
{
    public double Radius { get; set; }

    // Expression bodied property - computed on every access
    public double Area => Math.PI * Radius * Radius;
    public double Circumference => 2 * Math.PI * Radius;
    public double Diameter => Radius * 2;
    public bool IsUnit => Radius == 1.0;
}

var circle = new Circle { Radius = 5 };
Console.WriteLine(circle.Area);          // 78.5398...
Console.WriteLine(circle.Circumference); // 31.4159...
```

> **Important:** `public double Area => ...` is a **computed property** (evaluated every access).
> It is NOT the same as `public double Area { get; } = ...` which is evaluated **once** at construction.

### 3. Property Getters and Setters

```csharp
public class Temperature
{
    private double _celsius;

    public double Celsius
    {
        get => _celsius;
        set => _celsius = value >= -273.15 ? value : throw new ArgumentException("Below absolute zero");
    }

    public double Fahrenheit
    {
        get => (_celsius * 9 / 5) + 32;
        set => _celsius = (value - 32) * 5 / 9;
    }

    public double Kelvin
    {
        get => _celsius + 273.15;
        set => _celsius = value - 273.15;
    }
}
```

### 4. Constructors

```csharp
public class Logger
{
    private readonly string _prefix;

    // Expression bodied constructor - single assignment
    public Logger(string prefix) => _prefix = prefix;
}

public class Connection
{
    public string Host { get; }
    public int Port { get; }

    // Works when you have a single expression (like a tuple assignment)
    public Connection(string host, int port) => (Host, Port) = (host, port);
}
```

### 5. Finalizers (Destructors)

```csharp
public class Resource
{
    ~Resource() => Console.WriteLine("Resource finalized");
}
```

### 6. Indexers

```csharp
public class Matrix
{
    private readonly double[,] _data;

    public Matrix(int rows, int cols) => _data = new double[rows, cols];

    public double this[int row, int col]
    {
        get => _data[row, col];
        set => _data[row, col] = value;
    }
}
```

### 7. Operators

```csharp
public record Money(decimal Amount, string Currency)
{
    public static Money operator +(Money a, Money b) =>
        a.Currency == b.Currency
            ? new Money(a.Amount + b.Amount, a.Currency)
            : throw new InvalidOperationException("Cannot add different currencies");

    public static Money operator -(Money a, Money b) =>
        a.Currency == b.Currency
            ? new Money(a.Amount - b.Amount, a.Currency)
            : throw new InvalidOperationException("Cannot subtract different currencies");

    public static implicit operator decimal(Money m) => m.Amount;
}
```

---

## Expression Bodied vs Block Body Comparison

```csharp
public class Product
{
    public string Name { get; set; }
    public decimal Price { get; set; }
    public decimal Tax { get; set; }

    // ❌ Block body - verbose for simple operations
    public decimal GetTotal_BlockBody()
    {
        return Price + Tax;
    }

    public string GetDisplayName_BlockBody()
    {
        return $"{Name} - ${Price:F2}";
    }

    public bool IsExpensive_BlockBody()
    {
        return Price > 100;
    }

    // ✅ Expression bodied - clean and readable
    public decimal GetTotal() => Price + Tax;
    public string GetDisplayName() => $"{Name} - ${Price:F2}";
    public bool IsExpensive() => Price > 100;

    // ✅ As properties - even cleaner
    public decimal Total => Price + Tax;
    public string DisplayName => $"{Name} - ${Price:F2}";
    public bool Expensive => Price > 100;
}
```

---

## Practical Examples

### Service Class
```csharp
public class UserService
{
    private readonly IUserRepository _repository;
    private readonly ILogger<UserService> _logger;

    public UserService(IUserRepository repository, ILogger<UserService> logger) =>
        (_repository, _logger) = (repository, logger);

    public Task<User?> GetByIdAsync(int id) => _repository.FindByIdAsync(id);
    public Task<IEnumerable<User>> GetAllAsync() => _repository.GetAllAsync();
    public Task<bool> ExistsAsync(int id) => _repository.AnyAsync(u => u.Id == id);
}
```

### Entity Class
```csharp
public class Order
{
    public int Id { get; set; }
    public List<OrderItem> Items { get; set; } = new();
    public DateTime CreatedAt { get; set; }
    public OrderStatus Status { get; set; }

    // Computed properties
    public decimal Subtotal => Items.Sum(i => i.Price * i.Quantity);
    public decimal Tax => Subtotal * 0.14m;
    public decimal Total => Subtotal + Tax;
    public int TotalItems => Items.Sum(i => i.Quantity);
    public bool IsEmpty => Items.Count == 0;
    public bool IsCompleted => Status == OrderStatus.Completed;
    public TimeSpan Age => DateTime.UtcNow - CreatedAt;
}
```

---

## When to Use and When Not to Use

### Use Expression Bodies When:
- The implementation is a **single expression**
- It improves **readability** by reducing noise
- For computed properties, simple methods, and delegates

### Avoid Expression Bodies When:
- The logic requires **multiple statements**
- The expression is **too long** (wraps awkwardly)
- It reduces readability (complex ternary chains)

```csharp
// ❌ Too complex for expression body
public string GetStatus() =>
    IsActive ? HasOrders ? Orders.Any(o => o.IsPending) ? "Active with pending" : "Active fulfilled" : "Active no orders" : "Inactive";

// ✅ Use block body for complex logic
public string GetStatus()
{
    if (!IsActive) return "Inactive";
    if (!HasOrders) return "Active no orders";
    return Orders.Any(o => o.IsPending) ? "Active with pending" : "Active fulfilled";
}
```

---

## Summary

| Member         | Syntax                                          |
|----------------|------------------------------------------------|
| Method         | `public int Add(int a, int b) => a + b;`      |
| Property       | `public int Total => Price + Tax;`             |
| Get/Set        | `get => _field; set => _field = value;`        |
| Constructor    | `public MyClass(int x) => _x = x;`            |
| Finalizer      | `~MyClass() => Cleanup();`                     |
| Indexer        | `public int this[int i] => _arr[i];`           |
| Operator       | `public static X operator +(X a, X b) => ...;` |
