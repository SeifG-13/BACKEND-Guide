# C# Fundamentals — Interview Questions

## Records & Value Types

**Q: What is the difference between `record`, `record struct`, and `class`?**
> `record` is a reference type with value-based equality and immutability by default. `record struct` is a value type with the same features. `class` uses reference equality by default. Records auto-generate `Equals`, `GetHashCode`, `ToString`, and support `with` expressions.

**Q: What does the `with` keyword do?**
> Creates a shallow copy of a record with specified properties changed: `var newPerson = person with { Name = "Jane" };`. The original remains unchanged (non-destructive mutation).

**Q: When would you use a `record` vs a `class`?**
> Records for DTOs, value objects, immutable data. Classes for entities with identity, mutable state, or complex behavior. Records are ideal when equality should be based on values rather than reference.

## Nullable Reference Types

**Q: What is the difference between `string` and `string?` with nullable reference types enabled?**
> `string` means non-nullable — the compiler warns if you might assign null. `string?` explicitly allows null. This is a compile-time feature; both are `System.String` at runtime.

**Q: Explain `?.`, `??`, `??=`, and `!` operators.**
> `?.` — null-conditional: access member only if not null. `??` — null-coalescing: provide default if null. `??=` — assign only if currently null. `!` — null-forgiving: suppress nullable warning (use sparingly).

## Async/Await

**Q: What happens when you call `.Result` or `.Wait()` on a Task?**
> It blocks the calling thread synchronously, which can cause deadlocks in UI or ASP.NET contexts because the synchronization context is blocked. Always use `await` instead.

**Q: What is the difference between `Task.WhenAll` and `Task.WhenAny`?**
> `WhenAll` waits for ALL tasks to complete and returns all results. `WhenAny` returns as soon as the FIRST task completes. `WhenAll` is for parallel execution; `WhenAny` for racing or timeout patterns.

**Q: What does `ConfigureAwait(false)` do?**
> It tells the awaiter not to capture the synchronization context, so the continuation runs on a thread pool thread instead of the original context. Used in library code to avoid deadlocks.

**Q: Can you explain the difference between concurrency and parallelism?**
> Concurrency is managing multiple tasks that can overlap (async/await — single thread switches between tasks). Parallelism is executing tasks simultaneously on multiple CPU cores (`Parallel.ForEach`, `Task.Run`).

## Generics

**Q: What are generic constraints and why use them?**
> Constraints restrict what types can be used as generic arguments: `where T : class` (reference type), `where T : struct` (value type), `where T : new()` (parameterless constructor), `where T : IEntity` (interface). They provide compile-time safety and allow accessing specific members.

**Q: What is the difference between `IEnumerable<T>`, `ICollection<T>`, and `IList<T>`?**
> `IEnumerable<T>` — read-only forward iteration. `ICollection<T>` — adds Count, Add, Remove. `IList<T>` — adds index-based access (`list[i]`). Use the narrowest interface your code needs.

## LINQ

**Q: What is deferred execution in LINQ?**
> LINQ queries are not executed when defined — they execute when enumerated (foreach, ToList, Count, etc.). This means the query is re-evaluated each time. Use `ToList()` to materialize and cache results.

**Q: What is the difference between `Select` and `SelectMany`?**
> `Select` maps each element to one output (1:1). `SelectMany` maps each element to a collection and flattens the results (1:many). Example: `orders.SelectMany(o => o.Items)` flattens all order items into one list.

**Q: What is the difference between `First`, `FirstOrDefault`, `Single`, and `SingleOrDefault`?**
> `First` — returns first match, throws if empty. `FirstOrDefault` — returns first or default if empty. `Single` — returns only match, throws if empty or multiple. `SingleOrDefault` — returns only match or default, throws if multiple.

## Extension Methods

**Q: What are extension methods and what are the rules?**
> Static methods in a static class with `this` keyword on the first parameter. They allow adding methods to existing types without modifying them. The class must be static, the method must be static, the first parameter must use `this`. They are resolved at compile-time (not virtual/polymorphic).

## Pattern Matching

**Q: Explain the different pattern matching patterns in C#.**
> Type pattern: `is string s`. Property pattern: `is { Length: > 5 }`. Relational: `is > 0 and < 100`. Logical: `is not null`. Positional: `is (0, 0)`. List: `is [1, 2, ..]`. Switch expressions combine these for clean conditional logic.
