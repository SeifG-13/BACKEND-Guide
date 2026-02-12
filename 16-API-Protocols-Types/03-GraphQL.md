# GraphQL

## What Is GraphQL?

GraphQL is a **query language for APIs** developed by Facebook. Instead of multiple REST endpoints returning fixed shapes, GraphQL exposes a single endpoint where clients request exactly the data they need — no more, no less.

```
REST — Multiple endpoints, fixed responses:
  GET /api/users/1           → { id, name, email, address, phone, ... }
  GET /api/users/1/orders    → [{ id, total, date, items, ... }]
  GET /api/users/1/reviews   → [{ id, rating, text, ... }]
  → 3 requests, lots of unused fields (over-fetching)

GraphQL — Single endpoint, flexible queries:
  POST /graphql
  {
    user(id: 1) {
      name
      orders { total }
    }
  }
  → 1 request, only the fields you need
```

---

## REST vs GraphQL Problems

```
Over-fetching (REST):
  GET /api/users/1 → returns 20 fields
  Mobile app only needs: name + avatar
  → Wasted bandwidth on 18 unused fields

Under-fetching (REST):
  Need: user + their orders + order products
  → GET /api/users/1
  → GET /api/users/1/orders
  → GET /api/orders/5/products
  → 3 separate HTTP requests

GraphQL solves both:
  POST /graphql → one request, exact fields needed
```

---

## Setting Up GraphQL in .NET (Hot Chocolate)

Hot Chocolate is the most popular GraphQL server for .NET:

```bash
dotnet add package HotChocolate.AspNetCore
dotnet add package HotChocolate.Data.EntityFramework
```

### Basic Setup

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("Default")));

builder.Services
    .AddGraphQLServer()
    .AddQueryType<Query>()
    .AddMutationType<Mutation>()
    .AddProjections()
    .AddFiltering()
    .AddSorting();

var app = builder.Build();

app.MapGraphQL();   // Single endpoint: /graphql

app.Run();
```

---

## Queries (Reading Data)

### Query Type

```csharp
public class Query
{
    // Get all products
    [UseProjection]
    [UseFiltering]
    [UseSorting]
    public IQueryable<Product> GetProducts([Service] AppDbContext db)
        => db.Products;

    // Get single product
    public async Task<Product?> GetProductById(
        int id,
        [Service] AppDbContext db)
        => await db.Products.FindAsync(id);

    // Get user with nested data
    [UseProjection]
    public IQueryable<User> GetUsers([Service] AppDbContext db)
        => db.Users;
}
```

### GraphQL Queries

```graphql
# Get all products (only name and price)
{
  products {
    name
    price
  }
}

# Get a specific product
{
  productById(id: 5) {
    name
    price
    category
  }
}

# Get users with their orders (nested)
{
  users {
    name
    email
    orders {
      id
      total
      items {
        productName
        quantity
      }
    }
  }
}

# Filtering and sorting
{
  products(
    where: { price: { gte: 100 }, category: { eq: "Electronics" } }
    order: { price: DESC }
  ) {
    name
    price
  }
}
```

---

## Mutations (Writing Data)

### Mutation Type

```csharp
public class Mutation
{
    public async Task<Product> AddProduct(
        AddProductInput input,
        [Service] AppDbContext db)
    {
        var product = new Product
        {
            Name = input.Name,
            Price = input.Price,
            Category = input.Category
        };

        db.Products.Add(product);
        await db.SaveChangesAsync();

        return product;
    }

    public async Task<Product?> UpdateProduct(
        int id,
        UpdateProductInput input,
        [Service] AppDbContext db)
    {
        var product = await db.Products.FindAsync(id);
        if (product is null) return null;

        if (input.Name is not null) product.Name = input.Name;
        if (input.Price.HasValue) product.Price = input.Price.Value;

        await db.SaveChangesAsync();
        return product;
    }

    public async Task<bool> DeleteProduct(
        int id,
        [Service] AppDbContext db)
    {
        var product = await db.Products.FindAsync(id);
        if (product is null) return false;

        db.Products.Remove(product);
        await db.SaveChangesAsync();
        return true;
    }
}

public record AddProductInput(string Name, decimal Price, string Category);
public record UpdateProductInput(string? Name, decimal? Price);
```

### GraphQL Mutations

```graphql
# Create
mutation {
  addProduct(input: { name: "Laptop", price: 999.99, category: "Electronics" }) {
    id
    name
    price
  }
}

# Update
mutation {
  updateProduct(id: 5, input: { price: 899.99 }) {
    id
    name
    price
  }
}

# Delete
mutation {
  deleteProduct(id: 5)
}
```

---

## Subscriptions (Real-Time)

GraphQL subscriptions use WebSockets for live updates:

```csharp
builder.Services
    .AddGraphQLServer()
    .AddQueryType<Query>()
    .AddMutationType<Mutation>()
    .AddSubscriptionType<Subscription>()
    .AddInMemorySubscriptions();

app.UseWebSockets();
app.MapGraphQL();
```

```csharp
public class Subscription
{
    [Subscribe]
    [Topic("ProductAdded")]
    public Product OnProductAdded([EventMessage] Product product)
        => product;
}

// Publish event in mutation
public class Mutation
{
    public async Task<Product> AddProduct(
        AddProductInput input,
        [Service] AppDbContext db,
        [Service] ITopicEventSender sender)
    {
        var product = new Product { Name = input.Name, Price = input.Price };
        db.Products.Add(product);
        await db.SaveChangesAsync();

        await sender.SendAsync("ProductAdded", product);

        return product;
    }
}
```

```graphql
# Client subscribes to real-time updates
subscription {
  onProductAdded {
    id
    name
    price
  }
}
```

---

## N+1 Problem and DataLoaders

```csharp
// Without DataLoader — N+1 queries:
// 1 query for orders, then 1 query per order to get user = N+1 queries

// With DataLoader — 2 queries total:
public class OrderType : ObjectType<Order>
{
    protected override void Configure(IObjectTypeDescriptor<Order> descriptor)
    {
        descriptor
            .Field(o => o.User)
            .ResolveWith<OrderResolvers>(r =>
                r.GetUserAsync(default!, default!, default!));
    }
}

public class OrderResolvers
{
    public async Task<User> GetUserAsync(
        [Parent] Order order,
        [Service] AppDbContext db,
        IResolverContext context)
    {
        return await context.BatchDataLoader<int, User>(
            async (ids, ct) =>
            {
                var users = await db.Users
                    .Where(u => ids.Contains(u.Id))
                    .ToDictionaryAsync(u => u.Id, ct);
                return users;
            },
            "UserById")
            .LoadAsync(order.UserId);
    }
}
```

---

## Authentication and Authorization

```csharp
builder.Services
    .AddGraphQLServer()
    .AddAuthorization()
    .AddQueryType<Query>()
    .AddMutationType<Mutation>();
```

```csharp
public class Query
{
    // Public — anyone can query products
    public IQueryable<Product> GetProducts([Service] AppDbContext db)
        => db.Products;

    // Requires authentication
    [Authorize]
    public IQueryable<Order> GetMyOrders(
        [Service] AppDbContext db,
        ClaimsPrincipal user)
    {
        var userId = int.Parse(user.FindFirstValue(ClaimTypes.NameIdentifier)!);
        return db.Orders.Where(o => o.UserId == userId);
    }

    // Requires admin role
    [Authorize(Roles = ["Admin"])]
    public IQueryable<User> GetAllUsers([Service] AppDbContext db)
        => db.Users;
}
```

---

## Error Handling

```csharp
public class Mutation
{
    public async Task<Product> AddProduct(
        AddProductInput input,
        [Service] AppDbContext db)
    {
        if (string.IsNullOrWhiteSpace(input.Name))
            throw new GraphQLException(
                ErrorBuilder.New()
                    .SetMessage("Product name is required")
                    .SetCode("VALIDATION_ERROR")
                    .Build());

        var exists = await db.Products.AnyAsync(p => p.Name == input.Name);
        if (exists)
            throw new GraphQLException(
                ErrorBuilder.New()
                    .SetMessage("Product already exists")
                    .SetCode("DUPLICATE")
                    .Build());

        // Create product...
    }
}
```

---

## REST vs GraphQL Comparison

| Feature              | REST                          | GraphQL                          |
|---------------------|-------------------------------|----------------------------------|
| Endpoints            | Multiple (/users, /orders)   | Single (/graphql)               |
| Data fetching        | Fixed response shape         | Client chooses fields           |
| Over-fetching        | Common                       | Eliminated                      |
| Under-fetching       | Common (multiple requests)   | Eliminated (nested queries)     |
| Caching              | Built-in (HTTP cache)        | More complex (POST requests)    |
| File uploads         | Simple (multipart)           | Requires extensions             |
| Learning curve       | Low                          | Medium                          |
| Tooling              | Broad                        | Playground, Voyager, codegen    |
| Best for             | Simple CRUD, public APIs     | Complex nested data, mobile     |

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| GraphQL                    | Query language — client requests exact fields needed |
| Query                      | Read operations (like GET)                       |
| Mutation                   | Write operations (like POST/PUT/DELETE)           |
| Subscription               | Real-time updates via WebSocket                  |
| Schema                     | Type definitions for the entire API              |
| Hot Chocolate               | Popular .NET GraphQL server                     |
| DataLoader                  | Batch queries to solve N+1 problem              |
| Over-fetching               | Getting more data than needed (REST problem)    |
| Under-fetching              | Needing multiple requests (REST problem)        |
| Single endpoint             | All queries go to POST /graphql                 |
