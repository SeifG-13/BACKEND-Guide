# Generics & Constraints

## What Are Generics?

Generics let you write **type-safe code that works with any type**. Instead of writing separate methods or classes for `int`, `string`, `User`, etc., you write it once with a **type parameter** `<T>`.

```csharp
// Without generics - you'd need one method per type
public int MaxInt(int a, int b) => a > b ? a : b;
public double MaxDouble(double a, double b) => a > b ? a : b;
public decimal MaxDecimal(decimal a, decimal b) => a > b ? a : b;

// With generics - one method handles all comparable types
public T Max<T>(T a, T b) where T : IComparable<T>
    => a.CompareTo(b) > 0 ? a : b;

// Usage
var maxInt = Max(10, 20);           // 20
var maxDouble = Max(3.14, 2.71);    // 3.14
var maxString = Max("zebra", "apple"); // "zebra"
```

---

## Generic Methods

```csharp
public class Utilities
{
    // Generic method with one type parameter
    public T GetDefault<T>() => default!;

    // Multiple type parameters
    public TOutput Convert<TInput, TOutput>(TInput input, Func<TInput, TOutput> converter)
        => converter(input);

    // Generic with return type inference
    public List<T> ToList<T>(params T[] items) => new List<T>(items);

    // Swap two values
    public void Swap<T>(ref T a, ref T b) => (a, b) = (b, a);
}

// Usage - type is often inferred
var utils = new Utilities();
var list = utils.ToList(1, 2, 3, 4, 5); // List<int> inferred
var result = utils.Convert("42", int.Parse); // TInput=string, TOutput=int inferred
```

---

## Generic Classes

```csharp
// A simple generic wrapper
public class Result<T>
{
    public T? Data { get; }
    public bool Success { get; }
    public string? Error { get; }

    private Result(T? data, bool success, string? error)
    {
        Data = data;
        Success = success;
        Error = error;
    }

    public static Result<T> Ok(T data) => new(data, true, null);
    public static Result<T> Fail(string error) => new(default, false, error);
}

// Usage
Result<User> userResult = Result<User>.Ok(new User { Name = "Ahmed" });
Result<int> countResult = Result<int>.Fail("Database unavailable");

if (userResult.Success)
    Console.WriteLine(userResult.Data!.Name);
```

### Generic Class with Multiple Type Parameters

```csharp
public class Pair<TFirst, TSecond>
{
    public TFirst First { get; set; }
    public TSecond Second { get; set; }

    public Pair(TFirst first, TSecond second)
    {
        First = first;
        Second = second;
    }

    public void Deconstruct(out TFirst first, out TSecond second)
    {
        first = First;
        second = Second;
    }
}

var pair = new Pair<string, int>("Age", 25);
var (label, value) = pair;
```

---

## Generic Interfaces

```csharp
// Generic repository interface
public interface IRepository<T> where T : class
{
    Task<T?> GetByIdAsync(int id);
    Task<IEnumerable<T>> GetAllAsync();
    Task<T> AddAsync(T entity);
    Task UpdateAsync(T entity);
    Task DeleteAsync(int id);
    Task<bool> ExistsAsync(int id);
}

// Implement for any entity
public class Repository<T> : IRepository<T> where T : class
{
    private readonly AppDbContext _context;
    private readonly DbSet<T> _dbSet;

    public Repository(AppDbContext context)
    {
        _context = context;
        _dbSet = context.Set<T>();
    }

    public async Task<T?> GetByIdAsync(int id)
        => await _dbSet.FindAsync(id);

    public async Task<IEnumerable<T>> GetAllAsync()
        => await _dbSet.ToListAsync();

    public async Task<T> AddAsync(T entity)
    {
        await _dbSet.AddAsync(entity);
        await _context.SaveChangesAsync();
        return entity;
    }

    public async Task UpdateAsync(T entity)
    {
        _dbSet.Update(entity);
        await _context.SaveChangesAsync();
    }

    public async Task DeleteAsync(int id)
    {
        var entity = await GetByIdAsync(id);
        if (entity is not null)
        {
            _dbSet.Remove(entity);
            await _context.SaveChangesAsync();
        }
    }

    public async Task<bool> ExistsAsync(int id)
        => await _dbSet.FindAsync(id) is not null;
}

// Usage - works for any entity
IRepository<User> userRepo = new Repository<User>(context);
IRepository<Order> orderRepo = new Repository<Order>(context);
```

---

## Generic Constraints

Constraints restrict what types can be used as type arguments:

### Available Constraints

| Constraint                 | Meaning                                             |
|---------------------------|-----------------------------------------------------|
| `where T : class`         | T must be a reference type                          |
| `where T : struct`        | T must be a value type                              |
| `where T : new()`         | T must have a parameterless constructor             |
| `where T : BaseClass`     | T must inherit from BaseClass                       |
| `where T : IInterface`    | T must implement IInterface                         |
| `where T : notnull`       | T must be non-nullable                              |
| `where T : unmanaged`     | T must be an unmanaged type (int, bool, etc.)       |
| `where T : class?`        | T must be a nullable reference type                 |
| `where T : U`             | T must derive from another type parameter U         |

### Examples

```csharp
// Must be a reference type
public class Cache<T> where T : class
{
    private readonly Dictionary<string, T> _items = new();

    public T? Get(string key) => _items.GetValueOrDefault(key);
    public void Set(string key, T value) => _items[key] = value;
}

// Must have a parameterless constructor
public T CreateInstance<T>() where T : new()
{
    return new T();
}

// Must implement an interface
public void SortItems<T>(List<T> items) where T : IComparable<T>
{
    items.Sort();
}

// Must inherit from a base class
public class EntityService<T> where T : BaseEntity
{
    public DateTime GetCreatedDate(T entity) => entity.CreatedAt;
    public bool IsActive(T entity) => entity.IsActive;
}

// Multiple constraints
public class Repository<T> where T : class, IEntity, new()
{
    public T CreateDefault()
    {
        var entity = new T();
        entity.Id = Guid.NewGuid();
        return entity;
    }
}

// Multiple type parameters with different constraints
public class Mapper<TSource, TDestination>
    where TSource : class
    where TDestination : class, new()
{
    public TDestination Map(TSource source)
    {
        var dest = new TDestination();
        // mapping logic...
        return dest;
    }
}
```

---

## Generic Constraints in Practice

### Base Entity Pattern

```csharp
public abstract class BaseEntity
{
    public int Id { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }
    public bool IsDeleted { get; set; }
}

public class User : BaseEntity
{
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
}

public class Product : BaseEntity
{
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}

// Generic service that works with any entity inheriting BaseEntity
public class EntityService<T> where T : BaseEntity
{
    private readonly DbSet<T> _dbSet;

    public EntityService(AppDbContext context)
    {
        _dbSet = context.Set<T>();
    }

    public async Task<T?> GetByIdAsync(int id)
        => await _dbSet.FirstOrDefaultAsync(e => e.Id == id && !e.IsDeleted);

    public async Task<List<T>> GetActiveAsync()
        => await _dbSet.Where(e => !e.IsDeleted).ToListAsync();

    public async Task SoftDeleteAsync(int id)
    {
        var entity = await _dbSet.FindAsync(id);
        if (entity is not null)
        {
            entity.IsDeleted = true;
            entity.UpdatedAt = DateTime.UtcNow;
            await _dbSet.Entry(entity).Context.SaveChangesAsync();
        }
    }
}
```

### Specification Pattern with Generics

```csharp
public interface ISpecification<T>
{
    Expression<Func<T, bool>> Criteria { get; }
    List<Expression<Func<T, object>>> Includes { get; }
    Expression<Func<T, object>>? OrderBy { get; }
    int? Take { get; }
    int? Skip { get; }
}

public abstract class BaseSpecification<T> : ISpecification<T>
{
    public Expression<Func<T, bool>> Criteria { get; }
    public List<Expression<Func<T, object>>> Includes { get; } = new();
    public Expression<Func<T, object>>? OrderBy { get; private set; }
    public int? Take { get; private set; }
    public int? Skip { get; private set; }

    protected BaseSpecification(Expression<Func<T, bool>> criteria)
    {
        Criteria = criteria;
    }

    protected void AddInclude(Expression<Func<T, object>> include) => Includes.Add(include);
    protected void SetOrderBy(Expression<Func<T, object>> orderBy) => OrderBy = orderBy;
    protected void SetPaging(int skip, int take) { Skip = skip; Take = take; }
}
```

---

## Covariance and Contravariance

### Covariance (`out` keyword)

Allows a generic type to be used as a **more derived type**:

```csharp
// IEnumerable<T> is covariant (out T)
IEnumerable<string> strings = new List<string> { "hello" };
IEnumerable<object> objects = strings; // OK: string derives from object

// Custom covariant interface
public interface IReadOnlyRepository<out T>
{
    T GetById(int id);
    IEnumerable<T> GetAll();
}

// Can assign IReadOnlyRepository<Dog> to IReadOnlyRepository<Animal>
IReadOnlyRepository<Dog> dogRepo = new DogRepository();
IReadOnlyRepository<Animal> animalRepo = dogRepo; // Covariance
```

### Contravariance (`in` keyword)

Allows a generic type to be used as a **less derived type**:

```csharp
// Action<T> is contravariant (in T)
Action<object> objectAction = obj => Console.WriteLine(obj);
Action<string> stringAction = objectAction; // OK: can handle strings too

// Custom contravariant interface
public interface IValidator<in T>
{
    bool Validate(T item);
}

// Can assign IValidator<Animal> to IValidator<Dog>
IValidator<Animal> animalValidator = new AnimalValidator();
IValidator<Dog> dogValidator = animalValidator; // Contravariance
```

---

## Summary

| Concept             | Example                                          |
|---------------------|--------------------------------------------------|
| Generic method      | `T Max<T>(T a, T b) where T : IComparable<T>`  |
| Generic class       | `class Result<T> { T Data; }`                   |
| Generic interface   | `interface IRepository<T> where T : class`       |
| `class` constraint  | `where T : class` - reference type only          |
| `struct` constraint | `where T : struct` - value type only             |
| `new()` constraint  | `where T : new()` - must have parameterless ctor |
| Base class          | `where T : BaseEntity`                           |
| Interface           | `where T : IComparable<T>`                       |
| Multiple            | `where T : class, IEntity, new()`                |
| Covariance          | `interface I<out T>` - output positions          |
| Contravariance      | `interface I<in T>` - input positions            |
