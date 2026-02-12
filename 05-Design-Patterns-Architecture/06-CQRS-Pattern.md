# CQRS Pattern

## What Is CQRS?

CQRS (Command Query Responsibility Segregation) separates **read operations** (queries) from **write operations** (commands) into different models.

```
Traditional (Single Model):
  Read & Write → Same Service → Same Model → Same Database

CQRS:
  Commands (Write) → Command Handler → Write Model → Database
  Queries  (Read)  → Query Handler  → Read Model  → Database (or cache)
```

```
┌─────────────┐         ┌──────────────────────┐
│   Client     │────────►│    Command Side       │
│              │         │  (Create, Update,     │
│              │         │   Delete)             │
│              │         │  ┌─────────────────┐  │
│              │         │  │ Command Handler  │  │      ┌──────────┐
│              │         │  │ (business logic) │──┼─────►│ Database │
│              │         │  └─────────────────┘  │      └──────────┘
│              │         └──────────────────────┘        ▲
│              │                                          │
│              │         ┌──────────────────────┐        │
│              │────────►│    Query Side         │        │
│              │         │  (Read, Search,       │        │
│              │         │   Reports)            │        │
│              │         │  ┌─────────────────┐  │        │
│              │         │  │  Query Handler   │──┼────────┘
│              │         │  │  (optimized read)│  │
│              │         │  └─────────────────┘  │
└─────────────┘         └──────────────────────┘
```

---

## Why CQRS?

| Problem                           | CQRS Solution                              |
|----------------------------------|--------------------------------------------|
| Read and write have different needs | Optimize each independently            |
| Complex queries slow down writes  | Separate read models (denormalized)       |
| Single model tries to do everything | Focused models for each purpose        |
| Scaling reads vs writes differently | Scale query side independently          |

---

## Commands (Write Side)

Commands **change state**. They represent an intent to do something.

```csharp
// Command = "I want to create a product"
public record CreateProductCommand(string Name, decimal Price, int CategoryId);

// Command = "I want to update a product"
public record UpdateProductCommand(int Id, string Name, decimal Price);

// Command = "I want to delete a product"
public record DeleteProductCommand(int Id);

// Command = "I want to place an order"
public record PlaceOrderCommand(int CustomerId, List<OrderItemDto> Items);
```

### Command Handlers

```csharp
public class CreateProductHandler
{
    private readonly AppDbContext _context;

    public CreateProductHandler(AppDbContext context) => _context = context;

    public async Task<int> HandleAsync(CreateProductCommand command)
    {
        // Validate business rules
        var categoryExists = await _context.Categories.AnyAsync(c => c.Id == command.CategoryId);
        if (!categoryExists)
            throw new NotFoundException("Category not found");

        var nameExists = await _context.Products.AnyAsync(p => p.Name == command.Name);
        if (nameExists)
            throw new ConflictException("Product name already exists");

        // Create entity
        var product = new Product
        {
            Name = command.Name,
            Price = command.Price,
            CategoryId = command.CategoryId
        };

        _context.Products.Add(product);
        await _context.SaveChangesAsync();

        return product.Id;
    }
}
```

**Command rules:**
- Commands **do not return data** (or only return the created ID)
- Commands contain **validation and business logic**
- Commands work with **rich domain entities**

---

## Queries (Read Side)

Queries **retrieve data** without changing state.

```csharp
// Query = "Give me a product by ID"
public record GetProductQuery(int Id);

// Query = "Give me all products with filters"
public record GetProductsQuery(
    string? Search,
    int? CategoryId,
    decimal? MinPrice,
    decimal? MaxPrice,
    int Page = 1,
    int PageSize = 10);

// Query = "Give me the sales report"
public record GetSalesReportQuery(DateTime StartDate, DateTime EndDate);
```

### Query Handlers

```csharp
public class GetProductHandler
{
    private readonly AppDbContext _context;

    public GetProductHandler(AppDbContext context) => _context = context;

    public async Task<ProductDetailDto?> HandleAsync(GetProductQuery query)
    {
        return await _context.Products
            .AsNoTracking()                          // Read-only optimization
            .Where(p => p.Id == query.Id)
            .Select(p => new ProductDetailDto        // Projection (no entity)
            {
                Id = p.Id,
                Name = p.Name,
                Price = p.Price,
                Category = p.Category.Name,
                ReviewCount = p.Reviews.Count,
                AverageRating = p.Reviews.Average(r => r.Rating)
            })
            .FirstOrDefaultAsync();
    }
}

public class GetProductsHandler
{
    private readonly AppDbContext _context;

    public GetProductsHandler(AppDbContext context) => _context = context;

    public async Task<PagedResult<ProductListDto>> HandleAsync(GetProductsQuery query)
    {
        var dbQuery = _context.Products
            .AsNoTracking()
            .Where(p => p.IsActive);

        if (!string.IsNullOrEmpty(query.Search))
            dbQuery = dbQuery.Where(p => p.Name.Contains(query.Search));

        if (query.CategoryId.HasValue)
            dbQuery = dbQuery.Where(p => p.CategoryId == query.CategoryId);

        var totalCount = await dbQuery.CountAsync();

        var items = await dbQuery
            .OrderBy(p => p.Name)
            .Skip((query.Page - 1) * query.PageSize)
            .Take(query.PageSize)
            .Select(p => new ProductListDto(p.Id, p.Name, p.Price, p.Category.Name))
            .ToListAsync();

        return new PagedResult<ProductListDto>(items, totalCount, query.Page, query.PageSize);
    }
}
```

**Query rules:**
- Queries **never modify** data
- Queries use **`AsNoTracking()`** for performance
- Queries use **projection** (Select to DTOs)
- Queries can use **denormalized read models** or **views**

---

## CQRS with MediatR

MediatR is the standard library for implementing CQRS in .NET:

```csharp
// Command
public record CreateProductCommand(string Name, decimal Price, int CategoryId)
    : IRequest<int>;

public class CreateProductHandler : IRequestHandler<CreateProductCommand, int>
{
    private readonly AppDbContext _context;

    public CreateProductHandler(AppDbContext context) => _context = context;

    public async Task<int> Handle(CreateProductCommand request, CancellationToken ct)
    {
        var product = new Product
        {
            Name = request.Name,
            Price = request.Price,
            CategoryId = request.CategoryId
        };
        _context.Products.Add(product);
        await _context.SaveChangesAsync(ct);
        return product.Id;
    }
}

// Query
public record GetProductQuery(int Id) : IRequest<ProductDto?>;

public class GetProductHandler : IRequestHandler<GetProductQuery, ProductDto?>
{
    private readonly AppDbContext _context;

    public GetProductHandler(AppDbContext context) => _context = context;

    public async Task<ProductDto?> Handle(GetProductQuery request, CancellationToken ct)
    {
        return await _context.Products
            .AsNoTracking()
            .Where(p => p.Id == request.Id)
            .Select(p => new ProductDto(p.Id, p.Name, p.Price))
            .FirstOrDefaultAsync(ct);
    }
}

// Controller
[HttpPost]
public async Task<IActionResult> Create(CreateProductCommand command)
{
    var id = await _mediator.Send(command);
    return CreatedAtAction(nameof(GetById), new { id }, null);
}

[HttpGet("{id}")]
public async Task<IActionResult> GetById(int id)
{
    var product = await _mediator.Send(new GetProductQuery(id));
    return product is not null ? Ok(product) : NotFound();
}
```

---

## When to Use CQRS

| Use CQRS When                           | Don't Use When                    |
|-----------------------------------------|-----------------------------------|
| Read and write patterns differ greatly  | Simple CRUD application           |
| Complex domain with business rules      | Read and write are similar        |
| Need to scale reads independently       | Small team / small project        |
| Complex reporting/search requirements   | Overhead isn't justified          |

---

## Summary

| Concept       | Description                                            |
|--------------|--------------------------------------------------------|
| Command       | Write operation — changes state                        |
| Query         | Read operation — returns data, no side effects         |
| Handler       | Processes a command or query                           |
| Separation    | Different models for reads vs writes                   |
| Commands      | Rich domain entities, validation, business logic       |
| Queries       | AsNoTracking, projection, optimized for reading        |
| MediatR       | Standard library for dispatching commands/queries      |
