# Specification Pattern

## What Is the Specification Pattern?

The Specification Pattern encapsulates **query logic** (filtering, sorting, includes, paging) into reusable, composable objects. Instead of writing query logic inside repositories, you define it in specification classes.

```
Without Specification:
  Repository has methods: GetActiveByCategory(), GetExpensiveProducts(), GetByNameAndPrice()...
  → Repository grows endlessly with every new query combination

With Specification:
  Specification defines: What to filter, what to include, how to sort, how to page
  Repository has ONE method: GetAsync(specification)
  → Clean repository, reusable queries
```

---

## Implementation

### Base Specification

```csharp
public interface ISpecification<T>
{
    Expression<Func<T, bool>>? Criteria { get; }
    List<Expression<Func<T, object>>> Includes { get; }
    List<string> IncludeStrings { get; }
    Expression<Func<T, object>>? OrderBy { get; }
    Expression<Func<T, object>>? OrderByDescending { get; }
    int? Take { get; }
    int? Skip { get; }
    bool IsPagingEnabled { get; }
}

public abstract class BaseSpecification<T> : ISpecification<T>
{
    public Expression<Func<T, bool>>? Criteria { get; }
    public List<Expression<Func<T, object>>> Includes { get; } = new();
    public List<string> IncludeStrings { get; } = new();
    public Expression<Func<T, object>>? OrderBy { get; private set; }
    public Expression<Func<T, object>>? OrderByDescending { get; private set; }
    public int? Take { get; private set; }
    public int? Skip { get; private set; }
    public bool IsPagingEnabled { get; private set; }

    // Constructor for all items (no filter)
    protected BaseSpecification() { }

    // Constructor with filter criteria
    protected BaseSpecification(Expression<Func<T, bool>> criteria)
    {
        Criteria = criteria;
    }

    protected void AddInclude(Expression<Func<T, object>> include)
        => Includes.Add(include);

    protected void AddInclude(string includeString)
        => IncludeStrings.Add(includeString);

    protected void SetOrderBy(Expression<Func<T, object>> orderBy)
        => OrderBy = orderBy;

    protected void SetOrderByDescending(Expression<Func<T, object>> orderByDesc)
        => OrderByDescending = orderByDesc;

    protected void ApplyPaging(int skip, int take)
    {
        Skip = skip;
        Take = take;
        IsPagingEnabled = true;
    }
}
```

### Specification Evaluator

Applies the specification to an `IQueryable<T>`:

```csharp
public static class SpecificationEvaluator<T> where T : BaseEntity
{
    public static IQueryable<T> GetQuery(IQueryable<T> inputQuery, ISpecification<T> spec)
    {
        var query = inputQuery;

        // Apply filter
        if (spec.Criteria is not null)
            query = query.Where(spec.Criteria);

        // Apply includes
        query = spec.Includes
            .Aggregate(query, (current, include) => current.Include(include));

        query = spec.IncludeStrings
            .Aggregate(query, (current, include) => current.Include(include));

        // Apply ordering
        if (spec.OrderBy is not null)
            query = query.OrderBy(spec.OrderBy);
        else if (spec.OrderByDescending is not null)
            query = query.OrderByDescending(spec.OrderByDescending);

        // Apply paging
        if (spec.IsPagingEnabled)
            query = query.Skip(spec.Skip!.Value).Take(spec.Take!.Value);

        return query;
    }
}
```

### Repository with Specification Support

```csharp
public interface IRepository<T> where T : BaseEntity
{
    Task<T?> GetByIdAsync(int id);
    Task<T?> GetAsync(ISpecification<T> spec);
    Task<IEnumerable<T>> ListAsync(ISpecification<T> spec);
    Task<int> CountAsync(ISpecification<T> spec);
    Task<T> AddAsync(T entity);
    void Update(T entity);
    void Delete(T entity);
}

public class Repository<T> : IRepository<T> where T : BaseEntity
{
    protected readonly AppDbContext _context;
    protected readonly DbSet<T> _dbSet;

    public Repository(AppDbContext context)
    {
        _context = context;
        _dbSet = context.Set<T>();
    }

    public async Task<T?> GetAsync(ISpecification<T> spec)
    {
        return await ApplySpecification(spec).FirstOrDefaultAsync();
    }

    public async Task<IEnumerable<T>> ListAsync(ISpecification<T> spec)
    {
        return await ApplySpecification(spec).ToListAsync();
    }

    public async Task<int> CountAsync(ISpecification<T> spec)
    {
        return await ApplySpecification(spec).CountAsync();
    }

    private IQueryable<T> ApplySpecification(ISpecification<T> spec)
    {
        return SpecificationEvaluator<T>.GetQuery(_dbSet.AsQueryable(), spec);
    }

    // ... other CRUD methods
}
```

---

## Creating Specifications

### Product Specifications

```csharp
// Get product by ID with category included
public class ProductByIdSpec : BaseSpecification<Product>
{
    public ProductByIdSpec(int id) : base(p => p.Id == id)
    {
        AddInclude(p => p.Category);
    }
}

// Get active products by category, sorted by name
public class ProductsByCategorySpec : BaseSpecification<Product>
{
    public ProductsByCategorySpec(int categoryId)
        : base(p => p.CategoryId == categoryId && p.IsActive)
    {
        AddInclude(p => p.Category);
        SetOrderBy(p => p.Name);
    }
}

// Get products with pagination and filtering
public class ProductFilterSpec : BaseSpecification<Product>
{
    public ProductFilterSpec(ProductFilter filter)
        : base(p =>
            (string.IsNullOrEmpty(filter.Search) || p.Name.Contains(filter.Search)) &&
            (!filter.MinPrice.HasValue || p.Price >= filter.MinPrice.Value) &&
            (!filter.MaxPrice.HasValue || p.Price <= filter.MaxPrice.Value) &&
            (!filter.CategoryId.HasValue || p.CategoryId == filter.CategoryId.Value) &&
            p.IsActive)
    {
        AddInclude(p => p.Category);

        // Sorting
        if (filter.SortBy == "price")
            SetOrderBy(p => p.Price);
        else if (filter.SortBy == "priceDesc")
            SetOrderByDescending(p => p.Price);
        else
            SetOrderBy(p => p.Name);

        // Paging
        ApplyPaging((filter.Page - 1) * filter.PageSize, filter.PageSize);
    }
}

// Count specification (for total count without paging)
public class ProductFilterCountSpec : BaseSpecification<Product>
{
    public ProductFilterCountSpec(ProductFilter filter)
        : base(p =>
            (string.IsNullOrEmpty(filter.Search) || p.Name.Contains(filter.Search)) &&
            (!filter.MinPrice.HasValue || p.Price >= filter.MinPrice.Value) &&
            (!filter.MaxPrice.HasValue || p.Price <= filter.MaxPrice.Value) &&
            (!filter.CategoryId.HasValue || p.CategoryId == filter.CategoryId.Value) &&
            p.IsActive)
    { }
}
```

---

## Usage in Services

```csharp
public class ProductService : IProductService
{
    private readonly IRepository<Product> _repo;

    public ProductService(IRepository<Product> repo) => _repo = repo;

    public async Task<ProductDto?> GetByIdAsync(int id)
    {
        var spec = new ProductByIdSpec(id);
        var product = await _repo.GetAsync(spec);
        return product?.ToDto();
    }

    public async Task<PagedResult<ProductDto>> GetFilteredAsync(ProductFilter filter)
    {
        var spec = new ProductFilterSpec(filter);
        var countSpec = new ProductFilterCountSpec(filter);

        var products = await _repo.ListAsync(spec);
        var totalCount = await _repo.CountAsync(countSpec);

        return new PagedResult<ProductDto>(
            products.Select(p => p.ToDto()).ToList(),
            totalCount,
            filter.Page,
            filter.PageSize);
    }
}
```

---

## Summary

| Concept              | Description                                           |
|---------------------|-------------------------------------------------------|
| Specification        | Encapsulates query logic in a reusable class         |
| `Criteria`           | Where clause (filtering)                             |
| `Includes`           | Navigation properties to load                        |
| `OrderBy`            | Sort expression                                      |
| `ApplyPaging`        | Skip/Take for pagination                             |
| Evaluator            | Converts specification to IQueryable operations      |
| Benefit              | Repository stays generic, queries are composable     |
