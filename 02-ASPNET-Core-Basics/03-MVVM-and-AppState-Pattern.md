# MVVM & AppState Pattern

## What Is MVVM?

MVVM (Model-View-ViewModel) is an architectural pattern that separates the **UI logic** from the **business logic**. While MVC is the standard for ASP.NET Core APIs, MVVM is prevalent in **Blazor**, **MAUI**, **WPF**, and frontend frameworks.

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│    MODEL     │◄────│  VIEWMODEL   │◄────│    VIEW     │
│              │────►│              │────►│             │
│  Data +      │     │  UI Logic +  │     │  UI Display │
│  Business    │     │  State +     │     │  (Razor,    │
│  Logic       │     │  Commands    │     │   XAML,     │
│              │     │              │     │   HTML)     │
└─────────────┘     └──────────────┘     └─────────────┘
                     Data Binding ◄──────► Two-Way
```

### MVVM vs MVC

| Aspect          | MVC                        | MVVM                         |
|-----------------|----------------------------|------------------------------|
| Pattern         | Request-response            | Data binding                 |
| Controller/VM   | Handles HTTP requests       | Manages UI state             |
| View updates    | Server returns new response | Automatic via data binding   |
| Best for        | Web APIs, server-rendered   | Blazor, MAUI, WPF, SPAs     |
| Communication   | One-way (request→response)  | Two-way data binding         |

---

## MVVM in Blazor

Blazor is where MVVM is most relevant in the .NET web ecosystem.

### Model

```csharp
// The data entity
public class TodoItem
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public bool IsCompleted { get; set; }
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
}
```

### ViewModel

```csharp
public class TodoViewModel : INotifyPropertyChanged
{
    private readonly ITodoService _todoService;
    private List<TodoItem> _todos = new();
    private string _newTodoTitle = string.Empty;
    private bool _isLoading;

    public TodoViewModel(ITodoService todoService)
    {
        _todoService = todoService;
    }

    // Properties with change notification
    public List<TodoItem> Todos
    {
        get => _todos;
        set { _todos = value; OnPropertyChanged(); }
    }

    public string NewTodoTitle
    {
        get => _newTodoTitle;
        set { _newTodoTitle = value; OnPropertyChanged(); }
    }

    public bool IsLoading
    {
        get => _isLoading;
        set { _isLoading = value; OnPropertyChanged(); }
    }

    // Computed properties
    public int CompletedCount => Todos.Count(t => t.IsCompleted);
    public int PendingCount => Todos.Count(t => !t.IsCompleted);

    // Commands (actions)
    public async Task LoadTodosAsync()
    {
        IsLoading = true;
        Todos = await _todoService.GetAllAsync();
        IsLoading = false;
    }

    public async Task AddTodoAsync()
    {
        if (string.IsNullOrWhiteSpace(NewTodoTitle)) return;

        var todo = await _todoService.CreateAsync(NewTodoTitle);
        Todos.Add(todo);
        NewTodoTitle = string.Empty;
    }

    public async Task ToggleTodoAsync(int id)
    {
        var todo = Todos.FirstOrDefault(t => t.Id == id);
        if (todo is null) return;

        todo.IsCompleted = !todo.IsCompleted;
        await _todoService.UpdateAsync(todo);
    }

    // INotifyPropertyChanged implementation
    public event PropertyChangedEventHandler? PropertyChanged;
    protected void OnPropertyChanged([CallerMemberName] string? name = null)
        => PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(name));
}
```

### View (Blazor Component)

```razor
@page "/todos"
@inject TodoViewModel VM

<h3>Todo List (@VM.PendingCount pending)</h3>

@if (VM.IsLoading)
{
    <p>Loading...</p>
}
else
{
    <div>
        <input @bind="VM.NewTodoTitle" placeholder="New todo..." />
        <button @onclick="VM.AddTodoAsync">Add</button>
    </div>

    @foreach (var todo in VM.Todos)
    {
        <div>
            <input type="checkbox"
                   checked="@todo.IsCompleted"
                   @onchange="() => VM.ToggleTodoAsync(todo.Id)" />
            <span class="@(todo.IsCompleted ? "completed" : "")">
                @todo.Title
            </span>
        </div>
    }

    <p>Completed: @VM.CompletedCount / @VM.Todos.Count</p>
}

@code {
    protected override async Task OnInitializedAsync()
    {
        await VM.LoadTodosAsync();
    }
}
```

---

## AppState Pattern

The AppState pattern provides a **centralized state container** that multiple components can share. Think of it as a global store for your application's state.

### Why AppState?

```
Problem: Component A updates data, but Component B doesn't know about it.

Without AppState:
┌──────────┐    ┌──────────┐    ┌──────────┐
│ Header   │    │ Sidebar  │    │ Content  │
│ (stale)  │    │ (stale)  │    │ (updated)│
└──────────┘    └──────────┘    └──────────┘

With AppState:
┌──────────┐    ┌──────────┐    ┌──────────┐
│ Header   │    │ Sidebar  │    │ Content  │
│ (synced) │    │ (synced) │    │ (synced) │
└─────┬────┘    └─────┬────┘    └─────┬────┘
      │               │               │
      └───────────────┼───────────────┘
                      │
              ┌───────────────┐
              │   APP STATE   │
              │ (single source│
              │  of truth)    │
              └───────────────┘
```

### Implementing AppState

```csharp
public class AppState
{
    // State properties
    public User? CurrentUser { get; private set; }
    public bool IsAuthenticated => CurrentUser is not null;
    public string Theme { get; private set; } = "light";
    public List<Notification> Notifications { get; private set; } = new();
    public CartState Cart { get; private set; } = new();

    // Event to notify subscribers of changes
    public event Action? OnChange;
    private void NotifyStateChanged() => OnChange?.Invoke();

    // State mutations (only through methods)
    public void SetUser(User user)
    {
        CurrentUser = user;
        NotifyStateChanged();
    }

    public void ClearUser()
    {
        CurrentUser = null;
        NotifyStateChanged();
    }

    public void ToggleTheme()
    {
        Theme = Theme == "light" ? "dark" : "light";
        NotifyStateChanged();
    }

    public void AddNotification(Notification notification)
    {
        Notifications.Add(notification);
        NotifyStateChanged();
    }

    public void AddToCart(Product product, int quantity)
    {
        Cart.AddItem(product, quantity);
        NotifyStateChanged();
    }
}

public class CartState
{
    public List<CartItem> Items { get; } = new();
    public decimal Total => Items.Sum(i => i.Price * i.Quantity);
    public int ItemCount => Items.Sum(i => i.Quantity);

    public void AddItem(Product product, int quantity)
    {
        var existing = Items.FirstOrDefault(i => i.ProductId == product.Id);
        if (existing is not null)
            existing.Quantity += quantity;
        else
            Items.Add(new CartItem(product.Id, product.Name, product.Price, quantity));
    }
}
```

### Registering AppState

```csharp
// Program.cs
// Scoped = one instance per user session (Blazor Server)
// Singleton = one instance for all (be careful with this)
builder.Services.AddScoped<AppState>();
```

### Using AppState in Components

```razor
@inject AppState State
@implements IDisposable

<div class="header">
    @if (State.IsAuthenticated)
    {
        <span>Welcome, @State.CurrentUser!.Name</span>
        <span>Cart: @State.Cart.ItemCount items ($@State.Cart.Total)</span>
        <button @onclick="Logout">Logout</button>
    }
    else
    {
        <a href="/login">Login</a>
    }
</div>

@code {
    protected override void OnInitialized()
    {
        State.OnChange += StateHasChanged;
    }

    private void Logout()
    {
        State.ClearUser();
    }

    public void Dispose()
    {
        State.OnChange -= StateHasChanged;
    }
}
```

---

## AppState for Backend APIs

Even in pure API backends, state management concepts apply:

### Request-Scoped State

```csharp
// Scoped service that holds per-request state
public class RequestContext
{
    public int? UserId { get; set; }
    public string? UserEmail { get; set; }
    public string? UserRole { get; set; }
    public string? TenantId { get; set; }
    public string? CorrelationId { get; set; }
}

// Populated by middleware
public class RequestContextMiddleware
{
    private readonly RequestDelegate _next;

    public RequestContextMiddleware(RequestDelegate next) => _next = next;

    public async Task InvokeAsync(HttpContext httpContext, RequestContext requestContext)
    {
        if (httpContext.User.Identity?.IsAuthenticated == true)
        {
            requestContext.UserId = int.Parse(
                httpContext.User.FindFirst(ClaimTypes.NameIdentifier)!.Value);
            requestContext.UserEmail = httpContext.User.FindFirst(ClaimTypes.Email)?.Value;
            requestContext.UserRole = httpContext.User.FindFirst(ClaimTypes.Role)?.Value;
        }

        requestContext.CorrelationId = httpContext.Request.Headers["X-Correlation-Id"]
            .FirstOrDefault() ?? Guid.NewGuid().ToString();

        await _next(httpContext);
    }
}

// Usage in services
public class OrderService
{
    private readonly RequestContext _context;

    public OrderService(RequestContext context) => _context = context;

    public async Task<Order> CreateOrderAsync(CreateOrderRequest request)
    {
        var order = new Order
        {
            UserId = _context.UserId!.Value,
            // ...
        };
        // ...
    }
}
```

---

## Summary

| Pattern     | Best For                  | Key Concept                          |
|-------------|---------------------------|--------------------------------------|
| **MVC**     | Web APIs, server-side     | Request → Controller → Response      |
| **MVVM**    | Blazor, MAUI, WPF        | Two-way data binding                 |
| **AppState**| Shared state across UI    | Centralized state + change events    |
| **Request Context** | Per-request API state | Scoped DI + middleware population |
