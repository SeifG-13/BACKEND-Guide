# Connection Pooling

## What Is Connection Pooling?

Opening a database connection is **expensive** — it involves TCP handshake, authentication, memory allocation, and protocol negotiation. Connection pooling **reuses existing connections** instead of creating new ones for every request.

```
Without Pooling:
  Request 1 → Open connection (50ms) → Query (5ms) → Close connection
  Request 2 → Open connection (50ms) → Query (5ms) → Close connection
  Request 3 → Open connection (50ms) → Query (5ms) → Close connection
  Total: 165ms (150ms wasted on connections)

With Pooling:
  Request 1 → Get from pool (0.1ms) → Query (5ms) → Return to pool
  Request 2 → Get from pool (0.1ms) → Query (5ms) → Return to pool
  Request 3 → Get from pool (0.1ms) → Query (5ms) → Return to pool
  Total: 15.3ms (connections reused)
```

---

## How It Works

```
Application starts → Pool created (empty)

Request 1:
  Pool: [empty]
  → Create new connection → Use it → Return to pool
  Pool: [conn1 (idle)]

Request 2:
  Pool: [conn1 (idle)]
  → Take conn1 from pool → Use it → Return to pool
  Pool: [conn1 (idle)]

Request 3 + Request 4 (concurrent):
  Pool: [conn1 (idle)]
  → Request 3 takes conn1
  → Request 4: no idle connections → Create conn2
  Pool: [conn1 (in use), conn2 (in use)]
  → Both finish → Return to pool
  Pool: [conn1 (idle), conn2 (idle)]
```

---

## ADO.NET Connection Pooling (Built-In)

**Connection pooling is enabled by default** in .NET. When you call `connection.Close()` or `Dispose()`, the connection returns to the pool — it doesn't actually close.

```csharp
// This REUSES connections from the pool automatically
await using var connection = new SqlConnection(connectionString);
await connection.OpenAsync();  // Gets connection from pool (or creates new)
// ... use connection
// connection.Dispose() → returns to pool, NOT closed
```

---

## Connection String Settings

Control pooling behavior via the connection string:

```json
{
  "ConnectionStrings": {
    "Default": "Server=localhost;Database=MyApp;User Id=sa;Password=pass;Min Pool Size=5;Max Pool Size=100;Connection Timeout=30;Connection Lifetime=300;"
  }
}
```

| Setting                  | Default | Description                                          |
|-------------------------|---------|------------------------------------------------------|
| `Pooling`                | true   | Enable/disable pooling                                |
| `Min Pool Size`          | 0      | Minimum connections kept open                         |
| `Max Pool Size`          | 100    | Maximum concurrent connections                        |
| `Connection Timeout`     | 15     | Seconds to wait for a connection from pool            |
| `Connection Lifetime`    | 0      | Max seconds a connection lives (0 = forever)          |
| `Connection Idle Timeout`| 300    | Seconds before idle connection is closed              |

```csharp
// Common configurations:

// Development
"Server=localhost;Database=Dev;Max Pool Size=10;Connection Timeout=5;"

// Production (high traffic)
"Server=prod-db;Database=Prod;Min Pool Size=10;Max Pool Size=200;Connection Timeout=30;"

// Disable pooling (testing only)
"Server=localhost;Database=Test;Pooling=false;"
```

---

## EF Core and Connection Pooling

### DbContext Pooling

EF Core has its own DbContext pooling that reuses DbContext instances:

```csharp
// Standard registration (new DbContext per request)
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(connectionString));

// Pooled registration (reuses DbContext instances) — faster
builder.Services.AddDbContextPool<AppDbContext>(options =>
    options.UseSqlServer(connectionString),
    poolSize: 128);  // Default: 1024
```

```
AddDbContext:     New DbContext → New connection from pool → Query → Dispose context
AddDbContextPool: Reuse DbContext → Reuse connection from pool → Query → Return both

DbContext pool saves:
  - Memory allocation for new DbContext
  - Model building / compilation overhead
  - ~15-20% faster for simple queries
```

### Limitations of DbContextPool

```
✗ DbContext constructor cannot accept custom services
✗ OnConfiguring is called only once (when first created)
✗ Don't store state in DbContext fields (gets reused!)
✗ Reset logic happens automatically but is limited

// This WON'T work with pooling:
public class AppDbContext : DbContext
{
    private readonly IUserContext _userContext;  // ✗ Custom service

    public AppDbContext(
        DbContextOptions options,
        IUserContext userContext)  // ✗ Can't inject with pooling
        : base(options)
    {
        _userContext = userContext;
    }
}

// Use AddDbContext instead if you need custom injections
```

### DbContextFactory (For Background Services)

```csharp
// Register
builder.Services.AddPooledDbContextFactory<AppDbContext>(options =>
    options.UseSqlServer(connectionString));

// Use in background services (where scoped DbContext isn't available)
public class CleanupService : BackgroundService
{
    private readonly IDbContextFactory<AppDbContext> _factory;

    public CleanupService(IDbContextFactory<AppDbContext> factory)
        => _factory = factory;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            await using var context = await _factory.CreateDbContextAsync(stoppingToken);

            await context.ExpiredTokens
                .Where(t => t.ExpiresAt < DateTime.UtcNow)
                .ExecuteDeleteAsync(stoppingToken);

            await Task.Delay(TimeSpan.FromHours(1), stoppingToken);
        }
    }
}
```

---

## Connection Pool Exhaustion

When all connections are in use and a new request comes in, it waits up to `Connection Timeout` seconds, then throws:

```
System.InvalidOperationException:
  Timeout expired. The timeout period elapsed prior to obtaining a
  connection from the pool. This may have been because all pooled
  connections were in use and max pool size was reached.
```

### Common Causes

```
✗ Not disposing connections/DbContext
✗ Long-running transactions holding connections
✗ Background tasks hogging connections
✗ Max Pool Size too low for traffic volume
✗ Connection leaks (forgotten Dispose)
```

### Prevention

```csharp
// ALWAYS use 'using' or 'await using' to dispose
await using var context = await _factory.CreateDbContextAsync();

// NEVER do this:
var context = new AppDbContext(options);
// ... use context
// Forgot to dispose! Connection leaked!

// Keep transactions short
await using var transaction = await context.Database.BeginTransactionAsync();
try
{
    // Do work quickly
    await transaction.CommitAsync();
}
catch
{
    await transaction.RollbackAsync();
    throw;
}
// Transaction disposed → connection returned to pool
```

---

## Monitoring Connection Pool

```csharp
// SQL Server: check active connections
// SELECT
//     DB_NAME(dbid) AS DatabaseName,
//     COUNT(dbid) AS ConnectionCount,
//     loginame AS LoginName
// FROM sys.sysprocesses
// GROUP BY dbid, loginame
// ORDER BY ConnectionCount DESC;

// .NET: monitor via events
// In Program.cs or startup
AppContext.SetSwitch("System.Data.SqlClient.EventSource", true);

// Or use health checks
builder.Services.AddHealthChecks()
    .AddSqlServer(connectionString, name: "database");
```

---

## Best Practices

```
✓ Always dispose DbContext and connections (use 'using')
✓ Use AddDbContextPool for better performance
✓ Set Min Pool Size for production (avoids cold start)
✓ Set Max Pool Size based on expected concurrent requests
✓ Keep transactions short — don't hold connections
✓ Use async methods (OpenAsync, SaveChangesAsync)
✓ Monitor connection usage in production

✗ Don't disable pooling in production
✗ Don't set Max Pool Size too high (each connection uses memory)
✗ Don't use static/singleton DbContext (thread-safety issues)
✗ Don't open connections manually when using EF Core
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Connection pooling         | Reuses database connections instead of creating new |
| Enabled by default         | ADO.NET pools connections automatically            |
| `Max Pool Size`            | Maximum concurrent connections (default: 100)     |
| `Min Pool Size`            | Connections kept open at minimum                  |
| `AddDbContextPool`         | Reuses DbContext instances too (faster)           |
| `IDbContextFactory`        | Create DbContext on demand (background services)  |
| Pool exhaustion            | All connections in use → timeout exception        |
| Always dispose             | `using` / `await using` returns to pool           |
| Keep transactions short    | Long transactions block connections               |
