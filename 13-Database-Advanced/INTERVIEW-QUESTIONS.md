# Database Advanced — Interview Questions

## SQL

**Q: What is the difference between INNER JOIN and LEFT JOIN?**
> INNER JOIN returns only rows with matches in both tables. LEFT JOIN returns all rows from the left table plus matching rows from the right (NULL if no match). Use LEFT JOIN when you want all records even without a match (e.g., all users including those with no orders).

**Q: What is a CTE and when would you use it?**
> Common Table Expression — a named temporary result set defined with `WITH`. Use for: readable complex queries, recursive queries (hierarchical data), and breaking queries into logical steps. Unlike subqueries, CTEs can be referenced multiple times and support recursion.

**Q: What are window functions?**
> Functions that operate over a "window" of rows related to the current row: `ROW_NUMBER()`, `RANK()`, `SUM() OVER()`, `LAG()`, `LEAD()`. Unlike GROUP BY, they don't collapse rows — each row keeps its identity. Use for: rankings, running totals, comparing with previous rows.

## Indexing

**Q: What is the difference between clustered and non-clustered indexes?**
> Clustered: physically sorts the table data (one per table, usually the primary key). Non-clustered: separate structure pointing to the data (multiple per table). Clustered index IS the table; non-clustered is like a book's index page pointing to chapters.

**Q: What is a covering index?**
> An index that includes all columns needed by a query — the database reads only the index, never the table (index-only scan). Created with `INCLUDE` columns. Example: index on `Email` with `INCLUDE(Name, Phone)` — a query selecting Name and Phone by Email never touches the table.

**Q: How do you decide what to index?**
> Index columns in: WHERE clauses, JOIN conditions, ORDER BY, GROUP BY. Put the most selective column first in composite indexes. Don't over-index — each index slows INSERT/UPDATE/DELETE and uses disk space. Use execution plans to find missing indexes.

## Transactions

**Q: Explain the ACID properties.**
> **Atomicity**: all operations succeed or all fail. **Consistency**: database moves from one valid state to another. **Isolation**: concurrent transactions don't interfere. **Durability**: committed data survives crashes. ACID guarantees reliable database operations.

**Q: What are isolation levels? Which should you use?**
> Read Uncommitted (dirty reads), Read Committed (default — only committed data), Repeatable Read (locked reads), Serializable (full isolation), Snapshot (MVCC). Use Read Committed for most cases. Snapshot for read-heavy workloads. Serializable for critical financial operations.

**Q: What is optimistic concurrency in EF Core?**
> Instead of locking rows, check if data changed since you read it. Add a `[Timestamp]` or `ConcurrencyToken` property. On `SaveChanges`, EF includes the original value in the WHERE clause. If the row was modified by someone else, `DbUpdateConcurrencyException` is thrown.

## Sharding & Scaling

**Q: What is database sharding?**
> Splitting data horizontally across multiple database instances by a shard key (e.g., UserId % 3). Shard 0 handles users 0,3,6..., Shard 1 handles 1,4,7..., etc. Benefits: linear scalability, smaller databases. Challenges: cross-shard queries, rebalancing, join limitations.

**Q: What is read/write splitting?**
> Write operations go to the primary database, read operations go to read replicas. Reduces load on the primary. EF Core supports this with interceptors that route queries. Caveat: replication lag means reads might see slightly stale data.

## Connection Pooling

**Q: What is connection pooling and why is it important?**
> Reusing database connections instead of creating new ones per request. Creating a TCP connection + TLS + authentication takes ~50-100ms. With pooling, connections are returned to a pool and reused. ADO.NET enables pooling by default. `AddDbContextPool` also pools DbContext instances.

**Q: What causes pool exhaustion?**
> Not disposing connections/DbContexts (connections are never returned to the pool). Long-running transactions holding connections. Too many concurrent requests with a small pool. Fix: always use `using` or DI (auto-dispose), increase `Max Pool Size`, optimize query duration.

## Query Optimization

**Q: What is `ExecuteUpdateAsync` / `ExecuteDeleteAsync` and why is it faster?**
> EF Core 7+ methods that run UPDATE/DELETE directly in the database without loading entities into memory. `ExecuteDeleteAsync`: deletes matching rows. `ExecuteUpdateAsync`: updates specific columns. Avoids the overhead of: SELECT → deserialize → track → modify → generate UPDATE → execute.

**Q: How do you debug slow EF Core queries?**
> Use `.ToQueryString()` to see generated SQL. Enable EF Core logging (`EnableSensitiveDataLogging`). Check execution plans in SSMS. Look for: N+1 queries, missing indexes, unnecessary includes, cartesian explosions. Use `AsSplitQuery()` for multiple includes.
