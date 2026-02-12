# Async/Await & Task-Based Programming

## Why Async?

Synchronous code **blocks the thread** while waiting for I/O operations (database queries, HTTP calls, file reads). In a web server, this means a thread sits idle doing nothing while waiting — wasting resources.

Async code **frees the thread** during waits, allowing it to handle other requests.

```csharp
// Synchronous - thread is blocked during database call
public User GetUser(int id)
{
    var user = _context.Users.Find(id); // Thread waits here doing nothing
    return user;
}

// Asynchronous - thread is freed during database call
public async Task<User> GetUserAsync(int id)
{
    var user = await _context.Users.FindAsync(id); // Thread goes back to pool
    return user;
}
```

---

## The Basics: Task, async, await

### `Task` and `Task<T>`

- `Task` — represents an async operation that returns **nothing** (like `void`)
- `Task<T>` — represents an async operation that returns a **value of type T**

```csharp
// Returns nothing
public Task SendEmailAsync(string to, string body) { ... }

// Returns a User
public Task<User> GetUserAsync(int id) { ... }

// Returns a list
public Task<List<Order>> GetOrdersAsync() { ... }

// Returns a bool
public Task<bool> ExistsAsync(int id) { ... }
```

### `async` and `await`

- `async` marks a method as asynchronous
- `await` pauses execution until the awaited task completes, **without blocking the thread**

```csharp
public async Task<OrderSummary> GetOrderSummaryAsync(int orderId)
{
    // Each await frees the thread while waiting
    var order = await _orderRepository.GetByIdAsync(orderId);
    var customer = await _customerRepository.GetByIdAsync(order.CustomerId);
    var items = await _orderItemRepository.GetByOrderIdAsync(orderId);

    return new OrderSummary
    {
        OrderId = order.Id,
        CustomerName = customer.Name,
        Items = items,
        Total = items.Sum(i => i.Price * i.Quantity)
    };
}
```

---

## How Async/Await Works Under the Hood

```
1. Method starts running synchronously
2. Hits first `await` → checks if task is complete
   - If complete: continues synchronously
   - If not complete: saves state, returns Task to caller, thread goes back to pool
3. When awaited task completes → picks up a thread from pool
4. Restores state and continues from where it left off
5. Repeats for each `await`
6. When method completes → sets the result on the returned Task
```

---

## Common Async Patterns

### Sequential Execution (One After Another)

```csharp
public async Task<DashboardData> GetDashboardAsync(int userId)
{
    // These run one after another (each waits for the previous)
    var user = await _userService.GetByIdAsync(userId);
    var orders = await _orderService.GetByUserIdAsync(userId);
    var notifications = await _notificationService.GetUnreadAsync(userId);

    return new DashboardData(user, orders, notifications);
}
```

### Parallel Execution (All at Once)

When tasks are **independent**, run them simultaneously:

```csharp
public async Task<DashboardData> GetDashboardAsync(int userId)
{
    // Start all tasks at once (no await yet)
    var userTask = _userService.GetByIdAsync(userId);
    var ordersTask = _orderService.GetByUserIdAsync(userId);
    var notificationsTask = _notificationService.GetUnreadAsync(userId);

    // Wait for all to complete simultaneously
    await Task.WhenAll(userTask, ordersTask, notificationsTask);

    return new DashboardData(
        userTask.Result,
        ordersTask.Result,
        notificationsTask.Result
    );
}
```

### `Task.WhenAll` — Wait for All

```csharp
// Process multiple items in parallel
public async Task<List<ProductDto>> GetProductsWithDetailsAsync(List<int> productIds)
{
    var tasks = productIds.Select(id => GetProductDetailAsync(id));
    var results = await Task.WhenAll(tasks);
    return results.ToList();
}
```

### `Task.WhenAny` — First to Complete

```csharp
// Use the fastest responding service
public async Task<WeatherData> GetWeatherAsync(string city)
{
    var task1 = _weatherApi1.GetAsync(city);
    var task2 = _weatherApi2.GetAsync(city);

    var completedTask = await Task.WhenAny(task1, task2);
    return await completedTask;
}

// Timeout pattern
public async Task<T> WithTimeout<T>(Task<T> task, TimeSpan timeout)
{
    var completedTask = await Task.WhenAny(task, Task.Delay(timeout));
    if (completedTask == task)
        return await task;

    throw new TimeoutException();
}
```

---

## Returning Tasks

### Directly Return a Task (No State Machine)

When your method just wraps another async call, you can skip `async/await`:

```csharp
// ❌ Unnecessary async/await - creates overhead
public async Task<User?> GetUserAsync(int id)
{
    return await _repository.FindByIdAsync(id);
}

// ✅ Direct return - no state machine overhead
public Task<User?> GetUserAsync(int id)
{
    return _repository.FindByIdAsync(id);
}

// ⚠️ BUT use async/await when you have logic around the call
public async Task<User> GetUserAsync(int id)
{
    var user = await _repository.FindByIdAsync(id);
    if (user is null)
        throw new NotFoundException($"User {id} not found");
    return user;
}
```

### ValueTask for Hot Paths

`ValueTask<T>` avoids heap allocation when the result is often available synchronously (like caching):

```csharp
public ValueTask<Product?> GetProductAsync(int id)
{
    // Check cache first - synchronous, no allocation
    if (_cache.TryGetValue(id, out var cached))
        return ValueTask.FromResult<Product?>(cached);

    // Cache miss - actually go async
    return new ValueTask<Product?>(LoadProductAsync(id));
}

private async Task<Product?> LoadProductAsync(int id)
{
    var product = await _repository.FindByIdAsync(id);
    if (product is not null)
        _cache[id] = product;
    return product;
}
```

---

## Cancellation with CancellationToken

Always support cancellation for long-running operations:

```csharp
public async Task<List<Product>> GetAllProductsAsync(CancellationToken cancellationToken = default)
{
    return await _context.Products
        .Where(p => p.IsActive)
        .OrderBy(p => p.Name)
        .ToListAsync(cancellationToken);
}

public async Task<byte[]> DownloadFileAsync(string url, CancellationToken cancellationToken)
{
    var response = await _httpClient.GetAsync(url, cancellationToken);
    response.EnsureSuccessStatusCode();
    return await response.Content.ReadAsByteArrayAsync(cancellationToken);
}

// In a controller
[HttpGet("products")]
public async Task<IActionResult> GetProducts(CancellationToken cancellationToken)
{
    // ASP.NET Core automatically cancels this token if the client disconnects
    var products = await _productService.GetAllProductsAsync(cancellationToken);
    return Ok(products);
}
```

---

## Error Handling in Async Code

```csharp
// Exceptions in async methods are captured and placed on the Task
public async Task<User> GetUserAsync(int id)
{
    try
    {
        var user = await _repository.FindByIdAsync(id);
        return user ?? throw new NotFoundException("User not found");
    }
    catch (DbException ex)
    {
        _logger.LogError(ex, "Database error while fetching user {Id}", id);
        throw; // Re-throw to let caller handle it
    }
}

// Handling errors from WhenAll
public async Task ProcessBatchAsync(List<int> ids)
{
    var tasks = ids.Select(id => ProcessItemAsync(id));

    try
    {
        await Task.WhenAll(tasks);
    }
    catch
    {
        // Task.WhenAll throws only the first exception
        // Check individual tasks for all errors
        var failedTasks = tasks.Where(t => t.IsFaulted);
        foreach (var task in failedTasks)
        {
            _logger.LogError(task.Exception, "Task failed");
        }
    }
}
```

---

## Common Mistakes to Avoid

### 1. Async Void (Never Use Except for Event Handlers)

```csharp
// ❌ NEVER: async void - exceptions crash the process
public async void DeleteUser(int id)
{
    await _repository.DeleteAsync(id);
}

// ✅ ALWAYS: async Task
public async Task DeleteUserAsync(int id)
{
    await _repository.DeleteAsync(id);
}
```

### 2. Blocking on Async Code (.Result / .Wait())

```csharp
// ❌ NEVER: can cause deadlocks
var user = GetUserAsync(id).Result;
GetUserAsync(id).Wait();

// ✅ ALWAYS: await properly
var user = await GetUserAsync(id);
```

### 3. Forgetting to Await

```csharp
// ❌ Fire and forget - exceptions lost, execution order wrong
public async Task UpdateUserAsync(User user)
{
    _repository.UpdateAsync(user);       // Not awaited!
    _cache.InvalidateAsync(user.Id);     // Not awaited!
}

// ✅ Await everything
public async Task UpdateUserAsync(User user)
{
    await _repository.UpdateAsync(user);
    await _cache.InvalidateAsync(user.Id);
}
```

### 4. Unnecessary Async

```csharp
// ❌ Async adds overhead for synchronous work
public async Task<int> Add(int a, int b)
{
    return a + b; // No I/O - why async?
}

// ✅ Just return synchronously
public int Add(int a, int b) => a + b;
```

---

## Async Naming Convention

Always suffix async methods with `Async`:

```csharp
public interface IUserService
{
    Task<User?> GetByIdAsync(int id);
    Task<List<User>> GetAllAsync();
    Task<User> CreateAsync(CreateUserRequest request);
    Task UpdateAsync(int id, UpdateUserRequest request);
    Task DeleteAsync(int id);
    Task<bool> ExistsAsync(int id);
}
```

---

## Summary

| Concept              | Description                                              |
|----------------------|----------------------------------------------------------|
| `async`              | Marks a method as asynchronous                           |
| `await`              | Pauses until task completes, frees the thread            |
| `Task`               | Async operation returning void                           |
| `Task<T>`            | Async operation returning T                              |
| `ValueTask<T>`       | Lightweight Task for hot paths                           |
| `Task.WhenAll`       | Run multiple tasks in parallel                           |
| `Task.WhenAny`       | Wait for the first task to complete                      |
| `CancellationToken`  | Support for cancelling operations                        |
| Naming               | Always suffix with `Async`                               |
| Avoid                | `async void`, `.Result`, `.Wait()`, forgetting `await`   |
