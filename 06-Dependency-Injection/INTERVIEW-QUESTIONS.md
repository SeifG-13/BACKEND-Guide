# Dependency Injection — Interview Questions

## Fundamentals

**Q: What is Dependency Injection and why use it?**
> DI is a design pattern where dependencies are provided to a class instead of the class creating them. Benefits: loose coupling (depend on interfaces), testability (inject mocks), maintainability (swap implementations), single responsibility. ASP.NET Core has a built-in DI container.

**Q: What are the three service lifetimes? When do you use each?**
> **Transient**: new instance every injection — for stateless, lightweight services. **Scoped**: one instance per HTTP request — for DbContext, per-request state. **Singleton**: one instance for the app's lifetime — for HttpClient, caches, configuration. Rule: inner lifetime must be ≥ outer lifetime.

**Q: What is the captive dependency problem?**
> When a Singleton holds a reference to a Scoped service — the Scoped service lives as long as the Singleton (entire app), not per-request as intended. This causes stale data, memory leaks, and thread-safety issues. ASP.NET Core throws an error in Development mode (`ValidateScopes`).

## Registration

**Q: What is the difference between `AddScoped`, `TryAddScoped`, and `Replace`?**
> `AddScoped` always adds (even if already registered — results in multiple). `TryAddScoped` only adds if not already registered (prevents duplicates). `Replace` removes existing registration and adds a new one. Use `TryAdd` in libraries, `Replace` for overriding in tests.

**Q: How do you register multiple implementations of the same interface?**
> Register each implementation: `AddScoped<INotifier, EmailNotifier>()` then `AddScoped<INotifier, SmsNotifier>()`. Inject `IEnumerable<INotifier>` to get all. Injecting `INotifier` directly returns the last registered one.

## Patterns

**Q: What is the Factory pattern with DI?**
> When you need to choose an implementation at runtime based on logic. Register a factory function: `Func<string, IService>` that resolves the right implementation based on a key. .NET 8 introduced `Keyed Services` as a built-in solution.

**Q: What are Keyed Services in .NET 8?**
> A built-in way to register and resolve multiple implementations by a key: `AddKeyedScoped<INotifier, EmailNotifier>("email")`. Inject with `[FromKeyedServices("email")]`. Replaces manual factory patterns.

**Q: What is the Service Locator anti-pattern?**
> Using `IServiceProvider.GetService<T>()` directly in application code instead of constructor injection. Problems: hidden dependencies, harder to test, no compile-time safety. Use constructor injection instead. Service Locator is acceptable in factory patterns and middleware.

## Interface Segregation

**Q: How does Interface Segregation Principle relate to DI?**
> ISP says clients shouldn't depend on interfaces they don't use. In DI: split large interfaces into smaller, focused ones. A read-only service only needs `IProductReader`, not `IProductService` with write methods. This enables precise mocking in tests and clearer contracts.

## Best Practices

**Q: How many dependencies should a class have?**
> Generally 3-5. More than 5-7 suggests the class violates Single Responsibility Principle and should be split. Common exception: controllers that coordinate multiple services (consider using MediatR to reduce direct dependencies).

**Q: How do you handle DI in background services?**
> Background services (IHostedService) are Singleton. They can't inject Scoped services directly. Solution: inject `IServiceScopeFactory`, create a scope in each execution cycle, and resolve Scoped services from that scope.
