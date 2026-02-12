# Pattern Matching

## What Is Pattern Matching?

Pattern matching lets you **test a value against a pattern** and extract information from it. Instead of writing chains of `if-else` with casts and comparisons, you write expressive, declarative code.

```csharp
// Without pattern matching
if (shape != null && shape.GetType() == typeof(Circle))
{
    var circle = (Circle)shape;
    return Math.PI * circle.Radius * circle.Radius;
}

// With pattern matching
if (shape is Circle circle)
{
    return Math.PI * circle.Radius * circle.Radius;
}
```

---

## Type Patterns

Test if a value is a certain type and cast it in one step:

### `is` Pattern

```csharp
object value = "Hello World";

// Type pattern with variable
if (value is string text)
{
    Console.WriteLine(text.ToUpper()); // "HELLO WORLD"
}

// Negated pattern
if (value is not null)
{
    Console.WriteLine(value.ToString());
}

// Combined with logical patterns
if (value is string { Length: > 5 } longText)
{
    Console.WriteLine($"Long string: {longText}");
}
```

### Switch Statement

```csharp
public double CalculateArea(Shape shape)
{
    switch (shape)
    {
        case Circle c:
            return Math.PI * c.Radius * c.Radius;
        case Rectangle r:
            return r.Width * r.Height;
        case Triangle t:
            return 0.5 * t.Base * t.Height;
        default:
            throw new ArgumentException("Unknown shape");
    }
}
```

---

## Switch Expressions (C# 8)

A concise, expression-based form of switch:

```csharp
public double CalculateArea(Shape shape) => shape switch
{
    Circle c     => Math.PI * c.Radius * c.Radius,
    Rectangle r  => r.Width * r.Height,
    Triangle t   => 0.5 * t.Base * t.Height,
    _            => throw new ArgumentException("Unknown shape")
};
```

The `_` is the **discard pattern** — matches anything (like `default`).

### Returning Values

```csharp
public string GetGreeting(string language) => language switch
{
    "en" => "Hello",
    "ar" => "مرحبا",
    "fr" => "Bonjour",
    "es" => "Hola",
    _    => "Hi"
};

public decimal GetDiscount(CustomerType type) => type switch
{
    CustomerType.Regular  => 0.0m,
    CustomerType.Premium  => 0.10m,
    CustomerType.VIP      => 0.20m,
    CustomerType.Employee => 0.30m,
    _ => 0.0m
};
```

---

## Property Patterns

Match against **property values** of an object:

```csharp
public record Order(decimal Total, string Status, int ItemCount);

public string ClassifyOrder(Order order) => order switch
{
    { Total: > 1000, Status: "Pending" }   => "High-value pending order",
    { Total: > 1000 }                      => "High-value order",
    { ItemCount: 0 }                       => "Empty order",
    { Status: "Cancelled" }                => "Cancelled order",
    _                                      => "Regular order"
};
```

### Nested Property Patterns

```csharp
public record Address(string City, string Country);
public record Customer(string Name, Address Address);

public decimal GetShippingCost(Customer customer) => customer switch
{
    { Address.Country: "Egypt" }                        => 50m,
    { Address.Country: "Saudi Arabia" }                 => 100m,
    { Address: { Country: "UAE", City: "Dubai" } }      => 80m,
    { Address.Country: "UAE" }                          => 90m,
    _                                                    => 200m
};
```

---

## Relational Patterns (C# 9)

Use comparison operators in patterns:

```csharp
public string GetTemperatureDescription(double temp) => temp switch
{
    < 0    => "Freezing",
    < 10   => "Cold",
    < 20   => "Cool",
    < 30   => "Warm",
    < 40   => "Hot",
    >= 40  => "Extreme heat",
};

public string GetGrade(int score) => score switch
{
    >= 90 => "A",
    >= 80 => "B",
    >= 70 => "C",
    >= 60 => "D",
    _     => "F"
};
```

---

## Logical Patterns (C# 9)

Combine patterns with `and`, `or`, `not`:

```csharp
// AND pattern
public bool IsValidAge(int age) => age is >= 18 and <= 65;

// OR pattern
public bool IsWeekend(DayOfWeek day) => day is DayOfWeek.Saturday or DayOfWeek.Sunday;

// NOT pattern
public bool IsNotNull(object? obj) => obj is not null;

// Combined
public string ClassifyNumber(int number) => number switch
{
    < 0                  => "Negative",
    0                    => "Zero",
    > 0 and <= 10        => "Small positive",
    > 10 and <= 100      => "Medium positive",
    > 100                => "Large positive"
};

// Complex combinations
public decimal GetTax(Product product) => product switch
{
    { Category: "Food" or "Medicine" }                        => 0m,
    { Price: < 100 and > 0 }                                 => product.Price * 0.05m,
    { Category: "Electronics", Price: >= 100 }                => product.Price * 0.14m,
    { Category: not "Luxury" }                                => product.Price * 0.10m,
    _                                                         => product.Price * 0.25m
};
```

---

## Tuple Patterns

Match against multiple values at once using tuples:

```csharp
public string GetRockPaperScissors(string player1, string player2)
    => (player1, player2) switch
    {
        ("rock", "scissors")  => "Player 1 wins",
        ("scissors", "paper") => "Player 1 wins",
        ("paper", "rock")     => "Player 1 wins",
        ("scissors", "rock")  => "Player 2 wins",
        ("paper", "scissors") => "Player 2 wins",
        ("rock", "paper")     => "Player 2 wins",
        (_, _) when player1 == player2 => "Tie",
        _ => "Invalid input"
    };

// State machine
public string GetNextState(string currentState, string action) => (currentState, action) switch
{
    ("Idle", "Start")       => "Running",
    ("Running", "Pause")    => "Paused",
    ("Running", "Stop")     => "Stopped",
    ("Paused", "Resume")    => "Running",
    ("Paused", "Stop")      => "Stopped",
    (_, "Reset")            => "Idle",
    _                       => currentState
};
```

---

## List Patterns (C# 11)

Match against elements in arrays and lists:

```csharp
int[] numbers = { 1, 2, 3, 4, 5 };

var description = numbers switch
{
    []              => "Empty",
    [var single]    => $"Single element: {single}",
    [var first, ..] => $"Starts with {first}",
};

// More examples
string Describe(int[] arr) => arr switch
{
    [1, 2, 3]           => "Exactly 1, 2, 3",
    [1, ..]             => "Starts with 1",
    [.., 5]             => "Ends with 5",
    [_, _, _]           => "Exactly 3 elements",
    [> 0, > 0, ..var rest] => $"Starts with 2 positives, {rest.Length} more",
    { Length: > 10 }    => "More than 10 elements",
    _                   => "Something else"
};
```

---

## `when` Guards

Add additional conditions to patterns:

```csharp
public string ClassifyOrder(Order order) => order switch
{
    { Status: "Pending" } when order.CreatedAt < DateTime.UtcNow.AddDays(-7)
        => "Stale pending order",

    { Total: var t } when t > 500 && order.Customer.IsPremium
        => "Premium high-value order",

    { Items.Count: var c } when c > 10
        => "Bulk order",

    _ => "Standard order"
};
```

---

## Real-World Examples

### HTTP Response Handling
```csharp
public string HandleResponse(HttpResponseMessage response) => response.StatusCode switch
{
    HttpStatusCode.OK                  => "Success",
    HttpStatusCode.Created             => "Resource created",
    HttpStatusCode.NoContent           => "Success (no content)",
    HttpStatusCode.BadRequest          => "Invalid request",
    HttpStatusCode.Unauthorized        => "Authentication required",
    HttpStatusCode.Forbidden           => "Access denied",
    HttpStatusCode.NotFound            => "Resource not found",
    HttpStatusCode.TooManyRequests     => "Rate limited",
    var code when (int)code >= 500     => "Server error",
    _                                  => $"Unexpected: {response.StatusCode}"
};
```

### Validation
```csharp
public List<string> ValidateUser(CreateUserRequest request)
{
    List<string> errors = new();

    _ = request.Email switch
    {
        null or ""                             => errors.Add("Email is required") > 0,
        var e when !e.Contains('@')            => errors.Add("Invalid email format") > 0,
        { Length: > 255 }                      => errors.Add("Email too long") > 0,
        _                                      => true
    };

    _ = request.Age switch
    {
        < 0       => errors.Add("Age cannot be negative") > 0,
        < 18      => errors.Add("Must be 18 or older") > 0,
        > 120     => errors.Add("Invalid age") > 0,
        _         => true
    };

    return errors;
}
```

### Exception Handling
```csharp
public IActionResult HandleException(Exception ex) => ex switch
{
    NotFoundException notFound       => NotFound(notFound.Message),
    ValidationException validation   => BadRequest(validation.Errors),
    UnauthorizedAccessException      => Unauthorized(),
    TimeoutException                 => StatusCode(408, "Request timed out"),
    _ when ex.InnerException is not null => HandleException(ex.InnerException),
    _                                => StatusCode(500, "Internal server error")
};
```

---

## Summary

| Pattern                | Example                                     | Since |
|------------------------|---------------------------------------------|-------|
| Type pattern           | `x is string s`                             | C# 7  |
| Switch expression      | `x switch { ... }`                          | C# 8  |
| Property pattern       | `{ Name: "Admin" }`                         | C# 8  |
| Tuple pattern          | `(a, b) switch { ... }`                     | C# 8  |
| Relational             | `> 0`, `< 100`, `>= 18`                    | C# 9  |
| Logical                | `and`, `or`, `not`                          | C# 9  |
| List pattern           | `[1, .., 5]`                                | C# 11 |
| `when` guard           | `case X when condition`                     | C# 7  |
