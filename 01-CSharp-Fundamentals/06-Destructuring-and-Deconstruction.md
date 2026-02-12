# Destructuring & Deconstruction

## What Is Deconstruction?

Deconstruction lets you **unpack** an object or tuple into separate variables in a single statement. Instead of accessing properties one by one, you extract multiple values at once.

```csharp
// Without deconstruction
var point = GetPoint();
int x = point.X;
int y = point.Y;

// With deconstruction
var (x, y) = GetPoint();
```

---

## Tuple Deconstruction

### Basic Tuples

```csharp
// Creating a tuple
var person = ("Ahmed", 25, "Cairo");

// Deconstruct into named variables
var (name, age, city) = person;
Console.WriteLine(name);  // "Ahmed"
Console.WriteLine(age);   // 25
Console.WriteLine(city);  // "Cairo"

// With explicit types
(string name, int age, string city) = person;

// Named tuples
var coordinates = (Latitude: 30.0444, Longitude: 31.2357);
var (lat, lng) = coordinates;
```

### Discards with `_`

Use `_` to ignore values you don't need:

```csharp
var person = ("Ahmed", 25, "Cairo", "ahmed@email.com");

// Only need name and email
var (name, _, _, email) = person;
Console.WriteLine(name);   // "Ahmed"
Console.WriteLine(email);  // "ahmed@email.com"
```

### Method Return Tuples

```csharp
public (bool Success, string Message, int? Id) CreateUser(string name)
{
    // ... logic
    return (true, "User created", 42);
}

// Deconstruct the result
var (success, message, id) = CreateUser("Ahmed");
if (success)
{
    Console.WriteLine($"Created user {id}: {message}");
}
```

---

## Record Deconstruction

Records with positional parameters get **automatic deconstruction**:

```csharp
public record Person(string Name, int Age, string Email);
public record Point(double X, double Y);
public record Address(string Street, string City, string Country);

// Deconstruct records
var person = new Person("Ahmed", 25, "ahmed@email.com");
var (name, age, email) = person;

var point = new Point(3.5, 7.2);
var (x, y) = point;

// Deconstruct in foreach
List<Person> people = GetPeople();
foreach (var (n, a, e) in people)
{
    Console.WriteLine($"{n} is {a} years old");
}
```

---

## Custom Deconstruction (Deconstruct Method)

You can add deconstruction to **any class or struct** by implementing a `Deconstruct` method:

```csharp
public class User
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Email { get; set; }
    public DateTime CreatedAt { get; set; }

    // Deconstruct method - uses out parameters
    public void Deconstruct(out string name, out string email)
    {
        name = Name;
        email = Email;
    }

    // You can have multiple Deconstruct overloads
    public void Deconstruct(out int id, out string name, out string email)
    {
        id = Id;
        name = Name;
        email = Email;
    }

    public void Deconstruct(out int id, out string name, out string email, out DateTime createdAt)
    {
        id = Id;
        name = Name;
        email = Email;
        createdAt = CreatedAt;
    }
}

// Usage - compiler picks the right overload based on variable count
var user = new User { Id = 1, Name = "Ahmed", Email = "a@b.com", CreatedAt = DateTime.Now };

var (name, email) = user;                         // 2-parameter overload
var (id, name2, email2) = user;                   // 3-parameter overload
var (id2, name3, email3, created) = user;         // 4-parameter overload
```

### Extension Deconstruct Methods

Add deconstruction to types you don't own:

```csharp
// Add deconstruction to DateTime
public static class DateTimeExtensions
{
    public static void Deconstruct(this DateTime date, out int year, out int month, out int day)
    {
        year = date.Year;
        month = date.Month;
        day = date.Day;
    }

    public static void Deconstruct(this DateTime date, out DateOnly datePart, out TimeOnly timePart)
    {
        datePart = DateOnly.FromDateTime(date);
        timePart = TimeOnly.FromDateTime(date);
    }
}

// Usage
var (year, month, day) = DateTime.Now;
Console.WriteLine($"{year}-{month}-{day}");

var (datePart, timePart) = DateTime.Now;
Console.WriteLine($"Date: {datePart}, Time: {timePart}");

// Add deconstruction to KeyValuePair
public static class KeyValuePairExtensions
{
    public static void Deconstruct<TKey, TValue>(
        this KeyValuePair<TKey, TValue> kvp,
        out TKey key,
        out TValue value)
    {
        key = kvp.Key;
        value = kvp.Value;
    }
}
```

---

## Deconstruction in Different Contexts

### In `foreach` Loops

```csharp
// Dictionary iteration
var scores = new Dictionary<string, int>
{
    ["Ahmed"] = 95,
    ["Sara"] = 88,
    ["Omar"] = 92
};

foreach (var (name, score) in scores)
{
    Console.WriteLine($"{name}: {score}");
}

// List of tuples
var coordinates = new List<(double Lat, double Lng, string Label)>
{
    (30.0444, 31.2357, "Cairo"),
    (21.4225, 39.8262, "Mecca"),
    (25.2048, 55.2708, "Dubai")
};

foreach (var (lat, lng, label) in coordinates)
{
    Console.WriteLine($"{label}: ({lat}, {lng})");
}
```

### In LINQ

```csharp
var users = GetUsers();

// Deconstruct in Select
var names = users.Select(u =>
{
    var (name, _, email) = u;
    return $"{name} <{email}>";
});

// With tuples
var pairs = users
    .Select(u => (u.Name, u.Department))
    .Where(pair => pair.Department == "Engineering");

foreach (var (name, dept) in pairs)
{
    Console.WriteLine($"{name} - {dept}");
}
```

### In Pattern Matching

```csharp
public record Result(bool Success, string Message);

var result = GetResult();

// Deconstruction in is pattern
if (result is (true, var message))
{
    Console.WriteLine($"Success: {message}");
}

// In switch expression
var output = result switch
{
    (true, var msg)  => $"OK: {msg}",
    (false, var msg) => $"Error: {msg}"
};
```

### Variable Assignment

```csharp
// Assign to existing variables
int x, y;
(x, y) = GetPoint();

// Swap variables without temp
int a = 1, b = 2;
(a, b) = (b, a);
// a is now 2, b is now 1

// Multiple return values
(int min, int max) = GetRange();
```

---

## Real-World Examples

### API Response Handling
```csharp
public record ApiResult<T>(T? Data, bool Success, string? Error);

public async Task HandleUserRequest(int userId)
{
    var (data, success, error) = await _userService.GetUserAsync(userId);

    if (!success)
    {
        _logger.LogError("Failed to get user: {Error}", error);
        return;
    }

    ProcessUser(data!);
}
```

### Configuration Parsing
```csharp
public record ConnectionInfo(string Host, int Port, string Database);

public static ConnectionInfo ParseConnectionString(string connStr)
{
    // Parse logic...
    return new ConnectionInfo("localhost", 5432, "mydb");
}

// Usage
var (host, port, database) = ParseConnectionString(config.ConnectionString);
```

### Service Methods
```csharp
public (bool IsValid, List<string> Errors) ValidateOrder(Order order)
{
    var errors = new List<string>();

    if (order.Items.Count == 0)
        errors.Add("Order must have at least one item");
    if (order.Total <= 0)
        errors.Add("Order total must be positive");

    return (errors.Count == 0, errors);
}

// Usage
var (isValid, errors) = ValidateOrder(order);
if (!isValid)
{
    foreach (var error in errors)
        Console.WriteLine(error);
}
```

---

## Summary

| Concept                    | Example                                          |
|----------------------------|--------------------------------------------------|
| Tuple deconstruction       | `var (x, y) = (1, 2);`                          |
| Record deconstruction      | `var (name, age) = person;`                      |
| Discard                    | `var (name, _, _) = tuple;`                      |
| Custom `Deconstruct`       | `public void Deconstruct(out T1 a, out T2 b)`   |
| Extension deconstruct      | `public static void Deconstruct(this T obj, ...)` |
| In foreach                 | `foreach (var (k, v) in dict)`                   |
| Variable swap              | `(a, b) = (b, a);`                              |
| Pattern match              | `if (result is (true, var msg))`                 |
