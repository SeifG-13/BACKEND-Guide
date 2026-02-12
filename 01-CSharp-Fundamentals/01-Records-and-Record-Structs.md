# Records & Record Structs

## What Are Records?

Records are **reference types** introduced in C# 9 that provide built-in functionality for encapsulating data. They give you **value-based equality**, **immutability by default**, and concise syntax.

Think of records as classes that are optimized for holding **data** rather than behavior.

```csharp
// Standard class approach - verbose
public class PersonClass
{
    public string FirstName { get; init; }
    public string LastName { get; init; }

    // You'd need to manually override Equals, GetHashCode, ToString...
}

// Record approach - concise and powerful
public record Person(string FirstName, string LastName);
```

---

## Record vs Class vs Struct

| Feature                | `class`         | `record`         | `record struct`  | `struct`        |
|------------------------|-----------------|------------------|------------------|-----------------|
| Type                   | Reference       | Reference        | Value            | Value           |
| Equality               | Reference-based | Value-based      | Value-based      | Value-based     |
| Immutable by default?  | No              | Yes (`init`)     | No               | No              |
| `with` expression      | No              | Yes              | Yes              | No              |
| Deconstruction         | Manual          | Auto-generated   | Auto-generated   | Manual          |
| `ToString` override    | No              | Yes              | Yes              | No              |
| Inheritance            | Yes             | Yes (records)    | No               | No              |
| Heap/Stack             | Heap            | Heap             | Stack            | Stack           |

---

## Positional Records (Primary Constructor Syntax)

The most concise way to define a record:

```csharp
// Positional record - compiler generates properties, constructor, deconstructor
public record Person(string FirstName, string LastName, int Age);

// Usage
var person = new Person("Ahmed", "Hassan", 25);
Console.WriteLine(person.FirstName); // "Ahmed"
Console.WriteLine(person);           // Person { FirstName = Ahmed, LastName = Hassan, Age = 25 }
```

**What the compiler generates behind the scenes:**
```csharp
// The compiler creates something equivalent to:
public record Person
{
    public string FirstName { get; init; }
    public string LastName { get; init; }
    public int Age { get; init; }

    public Person(string firstName, string lastName, int age)
    {
        FirstName = firstName;
        LastName = lastName;
        Age = age;
    }

    public void Deconstruct(out string firstName, out string lastName, out int age)
    {
        firstName = FirstName;
        lastName = LastName;
        age = Age;
    }

    // Plus: Equals, GetHashCode, ToString, ==, != operators
}
```

---

## Standard (Nominal) Records

When you need more control:

```csharp
public record Employee
{
    public int Id { get; init; }
    public string Name { get; init; }
    public string Department { get; set; } // Mutable property
    public decimal Salary { get; init; }

    // You can add methods, computed properties, etc.
    public string DisplayInfo => $"{Name} - {Department}";
}
```

---

## Value-Based Equality

Records compare by **value**, not by reference:

```csharp
public record Point(int X, int Y);

var p1 = new Point(3, 4);
var p2 = new Point(3, 4);
var p3 = new Point(5, 6);

Console.WriteLine(p1 == p2);           // True  (value equality)
Console.WriteLine(p1.Equals(p2));      // True
Console.WriteLine(ReferenceEquals(p1, p2)); // False (different objects)
Console.WriteLine(p1 == p3);           // False

// Compare with class behavior:
// Two class instances with same data would return False with ==
```

---

## The `with` Expression (Non-Destructive Mutation)

Create a **copy** of a record with some properties changed:

```csharp
public record Product(string Name, decimal Price, string Category);

var original = new Product("Laptop", 999.99m, "Electronics");

// Create a modified copy - original stays unchanged
var discounted = original with { Price = 799.99m };
var renamed = original with { Name = "Gaming Laptop", Price = 1299.99m };

Console.WriteLine(original);   // Product { Name = Laptop, Price = 999.99, Category = Electronics }
Console.WriteLine(discounted); // Product { Name = Laptop, Price = 799.99, Category = Electronics }
Console.WriteLine(renamed);    // Product { Name = Gaming Laptop, Price = 1299.99, Category = Electronics }
```

---

## Record Structs (C# 10)

Value-type records - allocated on the **stack** instead of the heap:

```csharp
// Record struct - value type with record features
public record struct Coordinate(double Latitude, double Longitude);

// Readonly record struct - immutable value type
public readonly record struct Money(decimal Amount, string Currency);

// Usage
var coord = new Coordinate(36.7783, -119.4179);
var price = new Money(29.99m, "USD");

// with expressions work here too
var newPrice = price with { Amount = 39.99m };
```

**When to use `record struct` vs `record`:**
- Use `record struct` for small data (2-3 fields), frequently created/destroyed, no inheritance needed
- Use `record` for larger data, when you need inheritance, or reference semantics

---

## Record Inheritance

Records support inheritance (only `record`, not `record struct`):

```csharp
public record Animal(string Name, int Age);
public record Dog(string Name, int Age, string Breed) : Animal(Name, Age);
public record Cat(string Name, int Age, bool IsIndoor) : Animal(Name, Age);

var dog = new Dog("Rex", 5, "German Shepherd");
var cat = new Cat("Whiskers", 3, true);

Console.WriteLine(dog); // Dog { Name = Rex, Age = 5, Breed = German Shepherd }
Console.WriteLine(cat); // Cat { Name = Whiskers, Age = 3, IsIndoor = True }

// Equality respects runtime type
Animal animal1 = new Dog("Rex", 5, "German Shepherd");
Animal animal2 = new Cat("Rex", 5, true);
Console.WriteLine(animal1 == animal2); // False - different types
```

---

## Deconstruction

Records with positional parameters automatically support deconstruction:

```csharp
public record Address(string Street, string City, string Country);

var address = new Address("123 Main St", "Cairo", "Egypt");

// Deconstruct into variables
var (street, city, country) = address;
Console.WriteLine(city); // "Cairo"

// Partial deconstruction with discards
var (_, cityOnly, _) = address;
```

---

## Real-World Examples

### DTOs (Data Transfer Objects)
```csharp
public record CreateUserRequest(string Email, string Password, string FullName);
public record UserResponse(int Id, string Email, string FullName, DateTime CreatedAt);
```

### API Responses
```csharp
public record ApiResponse<T>(T Data, bool Success, string? Message = null);
public record PaginatedResponse<T>(
    IReadOnlyList<T> Items,
    int TotalCount,
    int Page,
    int PageSize
);
```

### Domain Events
```csharp
public record OrderPlaced(Guid OrderId, Guid CustomerId, decimal Total, DateTime PlacedAt);
public record PaymentProcessed(Guid OrderId, decimal Amount, string TransactionId);
```

### Configuration
```csharp
public record DatabaseSettings(string ConnectionString, int MaxRetries, TimeSpan Timeout);
public record JwtSettings(string Secret, string Issuer, string Audience, int ExpiryMinutes);
```

---

## Best Practices

1. **Use records for data, classes for behavior** - Records shine when the primary purpose is carrying data
2. **Prefer `init` over `set`** - Immutability prevents bugs and makes code predictable
3. **Use positional syntax for simple records** - Less boilerplate, more readable
4. **Use `readonly record struct` for small value types** - Better performance for small, frequently-used data
5. **Leverage `with` expressions** - Instead of mutating, create modified copies
6. **Use records for DTOs** - Perfect for request/response models in APIs

---

## Summary

| Concept              | Key Point                                              |
|----------------------|--------------------------------------------------------|
| `record`             | Reference type with value-based equality               |
| `record struct`      | Value type with record features                        |
| Positional syntax    | `record Person(string Name, int Age);`                 |
| `with` expression    | Non-destructive mutation: `person with { Age = 30 }`   |
| Equality             | Compares all properties by value                       |
| Deconstruction       | Auto-generated for positional records                  |
| Inheritance          | Supported for `record`, not `record struct`            |
