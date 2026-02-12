# Events & Delegates

## What Are Delegates?

A delegate is a **type-safe function pointer** — it holds a reference to a method and can invoke it later. Think of it as a variable that stores a method.

```
Regular variable:      int x = 42;         → stores a number
Delegate variable:     Action greet = SayHi;  → stores a method

Call it:               greet();             → executes SayHi()
```

---

## Delegate Basics

### Declaring and Using Delegates

```csharp
// 1. Declare a delegate type
public delegate int MathOperation(int a, int b);

// 2. Create methods that match the delegate signature
int Add(int a, int b) => a + b;
int Multiply(int a, int b) => a * b;

// 3. Assign and invoke
MathOperation operation = Add;
int result = operation(3, 4);       // 7

operation = Multiply;
result = operation(3, 4);           // 12
```

### Built-In Delegate Types

Instead of declaring custom delegates, use the built-in ones:

```csharp
// Action — returns void
Action                         sayHi = () => Console.WriteLine("Hi");
Action<string>                 greet = name => Console.WriteLine($"Hi {name}");
Action<string, int>            log = (msg, level) => Console.WriteLine($"[{level}] {msg}");

// Func — returns a value (last type parameter is return type)
Func<int>                      getRandom = () => Random.Shared.Next();
Func<int, int, int>            add = (a, b) => a + b;
Func<string, bool>             isValid = s => !string.IsNullOrEmpty(s);

// Predicate — returns bool (shortcut for Func<T, bool>)
Predicate<int>                 isEven = n => n % 2 == 0;
```

| Delegate      | Parameters        | Returns     | Example                        |
|--------------|-------------------|-------------|--------------------------------|
| `Action`      | 0-16 params      | `void`      | `Action<string>` log          |
| `Func`        | 0-16 params      | Last type   | `Func<int, string>` toString  |
| `Predicate`   | 1 param          | `bool`      | `Predicate<User>` isActive    |

---

## Multicast Delegates

A delegate can hold **multiple methods** — all are called when the delegate is invoked:

```csharp
Action<string> notify = Console.WriteLine;
notify += message => File.AppendAllText("log.txt", message);
notify += message => Debug.WriteLine(message);

notify("Something happened");
// Calls all three methods:
//   1. Console.WriteLine("Something happened")
//   2. File.AppendAllText(...)
//   3. Debug.WriteLine(...)

// Remove a handler
notify -= Console.WriteLine;
```

---

## What Are Events?

Events are a **restricted wrapper around delegates**. They follow the observer pattern — an object (publisher) notifies other objects (subscribers) when something happens.

```
Delegate: Anyone can invoke it (call it from outside)
Event:    Only the class that owns it can invoke it (raise it)

Publisher:   "Something happened!" → raises event
Subscribers: "I'm listening!" → handles event
```

---

## Event Basics

### Declaring and Raising Events

```csharp
public class OrderService
{
    // Declare event using EventHandler
    public event EventHandler<OrderEventArgs>? OrderCreated;

    public void CreateOrder(Order order)
    {
        // Save order to database...

        // Raise the event (notify subscribers)
        OrderCreated?.Invoke(this, new OrderEventArgs(order));
    }
}

// Event arguments
public class OrderEventArgs : EventArgs
{
    public Order Order { get; }
    public OrderEventArgs(Order order) => Order = order;
}
```

### Subscribing to Events

```csharp
var orderService = new OrderService();

// Subscribe to the event
orderService.OrderCreated += (sender, args) =>
{
    Console.WriteLine($"Order created: {args.Order.Id}");
};

orderService.OrderCreated += (sender, args) =>
{
    // Send confirmation email
    emailService.SendOrderConfirmation(args.Order);
};

orderService.OrderCreated += OnOrderCreated;  // Method reference

// Create order — both handlers are called
orderService.CreateOrder(new Order { Id = 1 });

// Unsubscribe
orderService.OrderCreated -= OnOrderCreated;

void OnOrderCreated(object? sender, OrderEventArgs args)
{
    Console.WriteLine($"Logging order {args.Order.Id}");
}
```

---

## Events vs Delegates

```csharp
// DELEGATE — can be invoked from outside
public Action<Order>? OnOrderCreated;

// Anyone can do this (dangerous):
service.OnOrderCreated?.Invoke(fakeOrder);  // ✓ Allowed
service.OnOrderCreated = null;              // ✓ Can overwrite all subscribers

// EVENT — can only be raised from inside the class
public event Action<Order>? OrderCreated;

// From outside:
service.OrderCreated?.Invoke(fakeOrder);    // ✗ Compile error
service.OrderCreated = null;                // ✗ Compile error
service.OrderCreated += MyHandler;          // ✓ Can subscribe
service.OrderCreated -= MyHandler;          // ✓ Can unsubscribe
```

| Feature              | Delegate                    | Event                          |
|---------------------|-----------------------------|--------------------------------|
| Invoke from outside  | Yes                        | No (only owner class)          |
| Assign `= null`      | Yes (overwrites all)       | No (only `+=` and `-=`)       |
| Subscribe `+=`       | Yes                        | Yes                            |
| Unsubscribe `-=`     | Yes                        | Yes                            |
| Encapsulation        | None                       | Protected — publisher controls |

---

## EventHandler Pattern

The standard .NET convention for events:

```csharp
// Standard pattern: EventHandler<TEventArgs>
public class ProductService
{
    public event EventHandler<ProductCreatedEventArgs>? ProductCreated;
    public event EventHandler<ProductDeletedEventArgs>? ProductDeleted;

    // Protected virtual method — allows derived classes to override
    protected virtual void OnProductCreated(ProductCreatedEventArgs args)
    {
        ProductCreated?.Invoke(this, args);
    }

    public async Task<Product> CreateAsync(CreateProductDto dto)
    {
        var product = new Product { Name = dto.Name, Price = dto.Price };
        // Save to database...

        OnProductCreated(new ProductCreatedEventArgs(product));
        return product;
    }
}

public class ProductCreatedEventArgs : EventArgs
{
    public Product Product { get; }
    public DateTime CreatedAt { get; } = DateTime.UtcNow;
    public ProductCreatedEventArgs(Product product) => Product = product;
}

public class ProductDeletedEventArgs : EventArgs
{
    public int ProductId { get; }
    public ProductDeletedEventArgs(int productId) => ProductId = productId;
}
```

---

## Using Delegates in ASP.NET Core

### Callback Parameters

```csharp
public class DataProcessor
{
    public async Task ProcessAsync(
        IEnumerable<Order> orders,
        Func<Order, Task> onProcessed,       // Callback for each processed order
        Action<Exception>? onError = null)    // Optional error callback
    {
        foreach (var order in orders)
        {
            try
            {
                // Process...
                await onProcessed(order);
            }
            catch (Exception ex)
            {
                onError?.Invoke(ex);
            }
        }
    }
}

// Usage
await processor.ProcessAsync(
    orders,
    onProcessed: async order => await SendConfirmationAsync(order),
    onError: ex => logger.LogError(ex, "Processing failed"));
```

### Middleware with Delegates

```csharp
// Delegates power the middleware pipeline
app.Use(async (context, next) =>
{
    // Before
    var stopwatch = Stopwatch.StartNew();

    await next();  // next is a Func<Task> — a delegate

    // After
    stopwatch.Stop();
    logger.LogInformation("Request took {Ms}ms", stopwatch.ElapsedMilliseconds);
});
```

---

## Common Pitfalls

### Memory Leaks — Always Unsubscribe

```csharp
// BAD — subscriber is never garbage collected
public class NotificationView
{
    public NotificationView(OrderService orderService)
    {
        orderService.OrderCreated += OnOrderCreated;
        // If NotificationView is disposed but OrderService lives on,
        // the handler keeps NotificationView alive → memory leak
    }

    private void OnOrderCreated(object? sender, OrderEventArgs e) { }
}

// GOOD — unsubscribe when done
public class NotificationView : IDisposable
{
    private readonly OrderService _orderService;

    public NotificationView(OrderService orderService)
    {
        _orderService = orderService;
        _orderService.OrderCreated += OnOrderCreated;
    }

    public void Dispose()
    {
        _orderService.OrderCreated -= OnOrderCreated;
    }

    private void OnOrderCreated(object? sender, OrderEventArgs e) { }
}
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Delegate                   | Type-safe function pointer                       |
| `Action<T>`               | Delegate that returns void                        |
| `Func<T, TResult>`        | Delegate that returns a value                     |
| `Predicate<T>`            | Delegate that returns bool                        |
| Multicast delegate         | One delegate, multiple method references         |
| Event                      | Restricted delegate — only owner can raise       |
| `EventHandler<T>`         | Standard .NET event pattern                       |
| `+=` / `-=`               | Subscribe / unsubscribe from events              |
| `?.Invoke()`              | Safely raise event (null check)                  |
| Memory leak                | Unsubscribe events when subscriber is disposed   |
