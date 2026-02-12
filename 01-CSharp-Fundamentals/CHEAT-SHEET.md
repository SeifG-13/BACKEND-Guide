# C# Fundamentals — Quick Revision Cheat Sheet

## Records
```csharp
public record ProductDto(string Name, decimal Price);           // Positional record
public record struct Point(int X, int Y);                       // Value-type record
var copy = original with { Name = "New" };                      // Non-destructive mutation
```

## Expression-Bodied Members
```csharp
public string FullName => $"{First} {Last}";                    // Property
public override string ToString() => Name;                      // Method
public Product(string name) => Name = name;                     // Constructor
```

## Nullable Reference Types
```csharp
string? nullable = null;                                        // Explicitly nullable
string nonNull = "value";                                       // Non-null by default
var length = nullable?.Length ?? 0;                              // Null-conditional + coalescing
var name = user!.Name;                                          // Null-forgiving (I know it's not null)
```

## Type Inference & Pattern Matching
```csharp
var list = new List<string>();                                   // var inference
List<string> items = [];                                         // Collection expression
if (obj is string { Length: > 5 } s) { }                        // Property pattern
var result = status switch { "A" => 1, "B" => 2, _ => 0 };     // Switch expression
```

## Destructuring
```csharp
var (name, age) = person;                                       // Deconstruct
var (first, _, last) = tuple;                                   // Discard with _
```

## Global Usings
```csharp
// GlobalUsings.cs
global using System.Text.Json;                                   // Available everywhere
global using Models = MyApp.Domain.Models;                       // Global alias
```

## Async/Await
```csharp
await Task.WhenAll(task1, task2);                                // Parallel
var result = await Task.WhenAny(task1, task2);                   // First to finish
await Parallel.ForEachAsync(items, async (item, ct) => { });     // Parallel foreach
// NEVER use .Result or .Wait() — causes deadlocks
```

## Generics
```csharp
public T Get<T>(int id) where T : class, IEntity, new()         // Constraints
public interface IRepository<T> where T : BaseEntity             // Interface generic
```

## Extension Methods
```csharp
public static class StringExtensions {
    public static bool IsNullOrEmpty(this string? s) => string.IsNullOrEmpty(s);
}
// Usage: "hello".IsNullOrEmpty();
```

## LINQ
```csharp
var result = products
    .Where(p => p.Price > 100)                                   // Filter
    .OrderBy(p => p.Name)                                        // Sort
    .Select(p => new { p.Name, p.Price })                        // Project
    .GroupBy(p => p.Category)                                     // Group
    .Skip(10).Take(5)                                            // Paginate
    .FirstOrDefault();                                           // Single result
```
