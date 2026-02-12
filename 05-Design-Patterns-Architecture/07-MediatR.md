# MediatR (Handlers, Requests, Notifications)

## What Is MediatR?

MediatR is a library that implements the **Mediator pattern** in .NET. It decouples the sender of a request from the handler that processes it. Instead of services calling each other directly, they communicate through MediatR.

```
Without MediatR:
  Controller → UserService → EmailService → LogService (tight coupling)

With MediatR:
  Controller → mediator.Send(command) → Handler (loose coupling)
```

---

## Setup

```bash
dotnet add package MediatR
```

```csharp
// Program.cs
builder.Services.AddMediatR(cfg =>
    cfg.RegisterServicesFromAssembly(typeof(Program).Assembly));
```

---

## Requests & Handlers (IRequest)

A request is sent and handled by **exactly one handler**:

### Request with Response

```csharp
// Request (what you want to do)
public record GetProductByIdQuery(int Id) : IRequest<ProductDto?>;

// Handler (how it's done)
public class GetProductByIdHandler : IRequestHandler<GetProductByIdQuery, ProductDto?>
{
    private readonly AppDbContext _context;

    public GetProductByIdHandler(AppDbContext context) => _context = context;

    public async Task<ProductDto?> Handle(GetProductByIdQuery request, CancellationToken ct)
    {
        return await _context.Products
            .AsNoTracking()
            .Where(p => p.Id == request.Id)
            .Select(p => new ProductDto(p.Id, p.Name, p.Price, p.Category.Name))
            .FirstOrDefaultAsync(ct);
    }
}
```

### Request without Response

```csharp
public record DeleteProductCommand(int Id) : IRequest;

public class DeleteProductHandler : IRequestHandler<DeleteProductCommand>
{
    private readonly AppDbContext _context;

    public DeleteProductHandler(AppDbContext context) => _context = context;

    public async Task Handle(DeleteProductCommand request, CancellationToken ct)
    {
        var product = await _context.Products.FindAsync(new object[] { request.Id }, ct)
            ?? throw new NotFoundException($"Product {request.Id} not found");

        _context.Products.Remove(product);
        await _context.SaveChangesAsync(ct);
    }
}
```

### Sending Requests

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IMediator _mediator;

    public ProductsController(IMediator mediator) => _mediator = mediator;

    [HttpGet("{id}")]
    public async Task<IActionResult> GetById(int id)
    {
        var product = await _mediator.Send(new GetProductByIdQuery(id));
        return product is not null ? Ok(product) : NotFound();
    }

    [HttpPost]
    public async Task<IActionResult> Create(CreateProductCommand command)
    {
        var id = await _mediator.Send(command);
        return CreatedAtAction(nameof(GetById), new { id }, null);
    }

    [HttpDelete("{id}")]
    public async Task<IActionResult> Delete(int id)
    {
        await _mediator.Send(new DeleteProductCommand(id));
        return NoContent();
    }
}
```

---

## Notifications (INotification)

Notifications are **published** to **multiple handlers**. Zero, one, or many handlers can respond.

```csharp
// Notification (something happened)
public record OrderPlacedNotification(
    int OrderId,
    int CustomerId,
    decimal Total) : INotification;

// Handler 1: Send confirmation email
public class OrderPlacedEmailHandler : INotificationHandler<OrderPlacedNotification>
{
    private readonly IEmailService _emailService;

    public OrderPlacedEmailHandler(IEmailService emailService) => _emailService = emailService;

    public async Task Handle(OrderPlacedNotification notification, CancellationToken ct)
    {
        await _emailService.SendOrderConfirmationAsync(
            notification.CustomerId, notification.OrderId);
    }
}

// Handler 2: Update inventory
public class OrderPlacedInventoryHandler : INotificationHandler<OrderPlacedNotification>
{
    private readonly AppDbContext _context;

    public OrderPlacedInventoryHandler(AppDbContext context) => _context = context;

    public async Task Handle(OrderPlacedNotification notification, CancellationToken ct)
    {
        // Reduce stock quantities...
    }
}

// Handler 3: Log the event
public class OrderPlacedLogHandler : INotificationHandler<OrderPlacedNotification>
{
    private readonly ILogger<OrderPlacedLogHandler> _logger;

    public OrderPlacedLogHandler(ILogger<OrderPlacedLogHandler> logger) => _logger = logger;

    public Task Handle(OrderPlacedNotification notification, CancellationToken ct)
    {
        _logger.LogInformation("Order {OrderId} placed for customer {CustomerId}, total: {Total}",
            notification.OrderId, notification.CustomerId, notification.Total);
        return Task.CompletedTask;
    }
}

// Publishing a notification (from a command handler)
public class PlaceOrderHandler : IRequestHandler<PlaceOrderCommand, int>
{
    private readonly AppDbContext _context;
    private readonly IMediator _mediator;

    public PlaceOrderHandler(AppDbContext context, IMediator mediator)
    {
        _context = context;
        _mediator = mediator;
    }

    public async Task<int> Handle(PlaceOrderCommand request, CancellationToken ct)
    {
        // Create order...
        var order = new Order { /* ... */ };
        _context.Orders.Add(order);
        await _context.SaveChangesAsync(ct);

        // Notify all handlers
        await _mediator.Publish(new OrderPlacedNotification(
            order.Id, order.CustomerId, order.Total), ct);

        return order.Id;
    }
}
```

---

## Pipeline Behaviors (Cross-Cutting Concerns)

Behaviors wrap around every request — like middleware for MediatR:

```
Request → Behavior 1 → Behavior 2 → Behavior 3 → Handler → Response
          (logging)    (validation)  (performance)
```

### Validation Behavior

```csharp
public class ValidationBehavior<TRequest, TResponse>
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    private readonly IEnumerable<IValidator<TRequest>> _validators;

    public ValidationBehavior(IEnumerable<IValidator<TRequest>> validators)
        => _validators = validators;

    public async Task<TResponse> Handle(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken ct)
    {
        if (_validators.Any())
        {
            var context = new ValidationContext<TRequest>(request);
            var results = await Task.WhenAll(
                _validators.Select(v => v.ValidateAsync(context, ct)));

            var failures = results
                .SelectMany(r => r.Errors)
                .Where(f => f is not null)
                .ToList();

            if (failures.Count > 0)
                throw new ValidationException(failures);
        }

        return await next();
    }
}
```

### Logging Behavior

```csharp
public class LoggingBehavior<TRequest, TResponse>
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    private readonly ILogger<LoggingBehavior<TRequest, TResponse>> _logger;

    public LoggingBehavior(ILogger<LoggingBehavior<TRequest, TResponse>> logger)
        => _logger = logger;

    public async Task<TResponse> Handle(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken ct)
    {
        var requestName = typeof(TRequest).Name;
        _logger.LogInformation("Handling {RequestName}: {@Request}", requestName, request);

        var stopwatch = Stopwatch.StartNew();
        var response = await next();
        stopwatch.Stop();

        _logger.LogInformation("Handled {RequestName} in {Duration}ms",
            requestName, stopwatch.ElapsedMilliseconds);

        return response;
    }
}
```

### Register Behaviors

```csharp
builder.Services.AddMediatR(cfg =>
{
    cfg.RegisterServicesFromAssembly(typeof(Program).Assembly);
    cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(LoggingBehavior<,>));
    cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(ValidationBehavior<,>));
});
```

---

## Full CRUD Feature with MediatR

```csharp
// ─── Commands ───
public record CreateProductCommand(string Name, decimal Price, int CategoryId) : IRequest<int>;
public record UpdateProductCommand(int Id, string Name, decimal Price) : IRequest<ProductDto>;
public record DeleteProductCommand(int Id) : IRequest;

// ─── Queries ───
public record GetProductQuery(int Id) : IRequest<ProductDto?>;
public record GetProductsQuery(string? Search, int Page, int PageSize) : IRequest<PagedResult<ProductDto>>;

// ─── Controller ───
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IMediator _mediator;
    public ProductsController(IMediator mediator) => _mediator = mediator;

    [HttpGet]
    public async Task<IActionResult> GetAll([FromQuery] GetProductsQuery query)
        => Ok(await _mediator.Send(query));

    [HttpGet("{id}")]
    public async Task<IActionResult> GetById(int id)
    {
        var result = await _mediator.Send(new GetProductQuery(id));
        return result is not null ? Ok(result) : NotFound();
    }

    [HttpPost]
    public async Task<IActionResult> Create(CreateProductCommand command)
    {
        var id = await _mediator.Send(command);
        return CreatedAtAction(nameof(GetById), new { id }, null);
    }

    [HttpPut("{id}")]
    public async Task<IActionResult> Update(int id, UpdateProductCommand command)
    {
        if (id != command.Id) return BadRequest();
        var result = await _mediator.Send(command);
        return Ok(result);
    }

    [HttpDelete("{id}")]
    public async Task<IActionResult> Delete(int id)
    {
        await _mediator.Send(new DeleteProductCommand(id));
        return NoContent();
    }
}
```

---

## Summary

| Concept             | Description                                         |
|--------------------|----------------------------------------------------- |
| `IRequest<T>`       | Request handled by exactly ONE handler              |
| `IRequestHandler`   | Handles a specific request                          |
| `INotification`     | Event handled by ZERO or MORE handlers              |
| `INotificationHandler` | Handles a specific notification                  |
| `IPipelineBehavior`  | Cross-cutting concern (logging, validation)         |
| `_mediator.Send()`   | Dispatch a request to its handler                   |
| `_mediator.Publish()` | Publish a notification to all handlers             |
