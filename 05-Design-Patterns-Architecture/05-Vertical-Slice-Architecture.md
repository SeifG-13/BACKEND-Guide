# Vertical Slice Architecture

## What Is Vertical Slice Architecture?

Instead of organizing code by **technical layers** (controllers, services, repositories), Vertical Slice Architecture organizes code by **features**. Each feature is a self-contained slice that cuts through all layers.

```
Traditional (Horizontal Layers):           Vertical Slices:
┌──────────────────────────┐              ┌────────┬────────┬────────┐
│      Controllers         │              │ Create │  Get   │ Delete │
├──────────────────────────┤              │ Product│ Product│ Product│
│      Services            │              │        │        │        │
├──────────────────────────┤              │ Ctrl   │ Ctrl   │ Ctrl   │
│      Repositories        │              │ Handler│ Handler│ Handler│
├──────────────────────────┤              │ Repo   │ Repo   │ Repo   │
│      Data Access         │              │ DB     │ DB     │ DB     │
└──────────────────────────┘              └────────┴────────┴────────┘
Changes cut ACROSS layers                 Changes are WITHIN one slice
```

---

## Why Vertical Slices?

| Problem with Layers                       | Solution with Slices                    |
|------------------------------------------|-----------------------------------------|
| Adding a feature touches 5+ files        | Feature is 1-2 files                    |
| Shared abstractions grow complex         | Each slice has its own simple code      |
| Changes ripple across layers             | Changes are isolated to one slice       |
| Repository per entity grows endlessly    | No shared repository needed             |
| Hard to understand a feature end-to-end  | Feature is fully visible in one place   |

---

## Project Structure

```
MyApp/
├── Features/
│   ├── Products/
│   │   ├── CreateProduct.cs          ← Request, Handler, Response, Validator
│   │   ├── GetProduct.cs
│   │   ├── GetProducts.cs
│   │   ├── UpdateProduct.cs
│   │   ├── DeleteProduct.cs
│   │   └── ProductsController.cs     ← Thin controller that calls handlers
│   │
│   ├── Orders/
│   │   ├── PlaceOrder.cs
│   │   ├── GetOrder.cs
│   │   ├── CancelOrder.cs
│   │   └── OrdersController.cs
│   │
│   └── Users/
│       ├── RegisterUser.cs
│       ├── LoginUser.cs
│       ├── GetUserProfile.cs
│       └── UsersController.cs
│
├── Common/                            ← Shared infrastructure
│   ├── BaseEntity.cs
│   ├── AppDbContext.cs
│   └── ApiResponse.cs
│
├── Program.cs
└── appsettings.json
```

---

## Feature File Structure

Each feature is a **single file** containing everything it needs:

### CreateProduct.cs

```csharp
namespace MyApp.Features.Products;

// ─── Request ───
public record CreateProductRequest(string Name, decimal Price, int CategoryId);

// ─── Response ───
public record CreateProductResponse(int Id, string Name, decimal Price);

// ─── Validator ───
public class CreateProductValidator : AbstractValidator<CreateProductRequest>
{
    public CreateProductValidator()
    {
        RuleFor(x => x.Name).NotEmpty().MaximumLength(200);
        RuleFor(x => x.Price).GreaterThan(0);
        RuleFor(x => x.CategoryId).GreaterThan(0);
    }
}

// ─── Handler ───
public class CreateProductHandler
{
    private readonly AppDbContext _context;

    public CreateProductHandler(AppDbContext context) => _context = context;

    public async Task<CreateProductResponse> HandleAsync(CreateProductRequest request)
    {
        var product = new Product
        {
            Name = request.Name,
            Price = request.Price,
            CategoryId = request.CategoryId
        };

        _context.Products.Add(product);
        await _context.SaveChangesAsync();

        return new CreateProductResponse(product.Id, product.Name, product.Price);
    }
}
```

### GetProducts.cs

```csharp
namespace MyApp.Features.Products;

public record GetProductsRequest(
    string? Search,
    int? CategoryId,
    int Page = 1,
    int PageSize = 10);

public record GetProductsResponse(
    List<ProductItem> Items,
    int TotalCount,
    int Page,
    int PageSize);

public record ProductItem(int Id, string Name, decimal Price, string Category);

public class GetProductsHandler
{
    private readonly AppDbContext _context;

    public GetProductsHandler(AppDbContext context) => _context = context;

    public async Task<GetProductsResponse> HandleAsync(GetProductsRequest request)
    {
        var query = _context.Products
            .Where(p => p.IsActive);

        if (!string.IsNullOrEmpty(request.Search))
            query = query.Where(p => p.Name.Contains(request.Search));

        if (request.CategoryId.HasValue)
            query = query.Where(p => p.CategoryId == request.CategoryId.Value);

        var totalCount = await query.CountAsync();

        var items = await query
            .OrderBy(p => p.Name)
            .Skip((request.Page - 1) * request.PageSize)
            .Take(request.PageSize)
            .Select(p => new ProductItem(
                p.Id,
                p.Name,
                p.Price,
                p.Category.Name))
            .ToListAsync();

        return new GetProductsResponse(items, totalCount, request.Page, request.PageSize);
    }
}
```

### Controller (Thin Orchestrator)

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly AppDbContext _context;

    public ProductsController(AppDbContext context) => _context = context;

    [HttpGet]
    public async Task<IActionResult> GetAll([FromQuery] GetProductsRequest request)
    {
        var handler = new GetProductsHandler(_context);
        var result = await handler.HandleAsync(request);
        return Ok(result);
    }

    [HttpGet("{id}")]
    public async Task<IActionResult> GetById(int id)
    {
        var handler = new GetProductHandler(_context);
        var result = await handler.HandleAsync(id);
        return result is not null ? Ok(result) : NotFound();
    }

    [HttpPost]
    public async Task<IActionResult> Create(CreateProductRequest request)
    {
        var handler = new CreateProductHandler(_context);
        var result = await handler.HandleAsync(request);
        return CreatedAtAction(nameof(GetById), new { id = result.Id }, result);
    }
}
```

---

## With MediatR (Common Pairing)

Vertical Slices often use MediatR to dispatch requests to handlers:

```csharp
// Feature file: CreateProduct.cs
public record CreateProductCommand(string Name, decimal Price, int CategoryId)
    : IRequest<CreateProductResponse>;

public record CreateProductResponse(int Id, string Name, decimal Price);

public class CreateProductHandler : IRequestHandler<CreateProductCommand, CreateProductResponse>
{
    private readonly AppDbContext _context;

    public CreateProductHandler(AppDbContext context) => _context = context;

    public async Task<CreateProductResponse> Handle(
        CreateProductCommand request, CancellationToken cancellationToken)
    {
        var product = new Product
        {
            Name = request.Name,
            Price = request.Price,
            CategoryId = request.CategoryId
        };

        _context.Products.Add(product);
        await _context.SaveChangesAsync(cancellationToken);

        return new CreateProductResponse(product.Id, product.Name, product.Price);
    }
}

// Controller becomes ultra-thin
[HttpPost]
public async Task<IActionResult> Create(CreateProductCommand command)
{
    var result = await _mediator.Send(command);
    return CreatedAtAction(nameof(GetById), new { id = result.Id }, result);
}
```

---

## Vertical Slice vs Clean Architecture

| Aspect              | Clean Architecture              | Vertical Slice                    |
|--------------------|----------------------------------|-----------------------------------|
| Organization        | By technical layer               | By feature                        |
| Adding a feature    | Touch 5+ files across layers     | 1-2 files in one folder           |
| Abstractions        | Heavy (repos, services, interfaces) | Light (handler per use case)   |
| Code reuse          | High (shared services)           | Lower (some duplication is OK)    |
| Complexity          | Higher upfront                   | Lower upfront                     |
| Best for            | Large, complex domains           | CRUD-heavy, rapid development     |
| Testability         | Test each layer                  | Test each feature                 |

---

## Summary

| Concept            | Description                                            |
|-------------------|--------------------------------------------------------|
| Vertical Slice     | One feature = one self-contained unit                 |
| Feature file       | Request + Response + Handler + Validator in one file  |
| No shared repos    | Each handler queries DbContext directly               |
| Thin controller    | Just dispatches to handlers                           |
| MediatR            | Common pattern for dispatching requests               |
| Duplication OK     | Some repetition is better than premature abstraction  |
