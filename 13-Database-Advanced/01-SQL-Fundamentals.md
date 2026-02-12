# SQL Fundamentals

## What Is SQL?

SQL (Structured Query Language) is the standard language for interacting with relational databases. Even when using EF Core, understanding SQL is essential for writing efficient queries, debugging performance issues, and working with raw SQL when needed.

```
Application Code (C#)
       ↓
  EF Core (LINQ)
       ↓
  Generated SQL
       ↓
  Database Engine (SQL Server, PostgreSQL, etc.)
       ↓
  Results
```

---

## Core SQL Operations (CRUD)

### SELECT — Read Data

```sql
-- All columns
SELECT * FROM Products;

-- Specific columns
SELECT Id, Name, Price FROM Products;

-- With alias
SELECT p.Name AS ProductName, p.Price AS UnitPrice
FROM Products p;

-- Distinct values
SELECT DISTINCT Category FROM Products;

-- Top N rows
SELECT TOP 10 * FROM Products ORDER BY Price DESC;
-- PostgreSQL: SELECT * FROM Products ORDER BY Price DESC LIMIT 10;
```

### INSERT — Create Data

```sql
-- Single row
INSERT INTO Products (Name, Price, CategoryId)
VALUES ('Laptop', 999.99, 1);

-- Multiple rows
INSERT INTO Products (Name, Price, CategoryId)
VALUES
    ('Laptop', 999.99, 1),
    ('Mouse', 29.99, 2),
    ('Keyboard', 79.99, 2);

-- Insert from another table
INSERT INTO ProductArchive (Name, Price)
SELECT Name, Price FROM Products WHERE IsDiscontinued = 1;
```

### UPDATE — Modify Data

```sql
-- Single row
UPDATE Products SET Price = 899.99 WHERE Id = 1;

-- Multiple columns
UPDATE Products
SET Price = 899.99, Name = 'Gaming Laptop', ModifiedAt = GETUTCDATE()
WHERE Id = 1;

-- Multiple rows
UPDATE Products SET Price = Price * 0.9 WHERE CategoryId = 5;  -- 10% discount
```

### DELETE — Remove Data

```sql
-- Single row
DELETE FROM Products WHERE Id = 1;

-- Multiple rows
DELETE FROM Products WHERE IsDiscontinued = 1;

-- Delete all rows (careful!)
DELETE FROM Products;
-- Or faster (can't rollback): TRUNCATE TABLE Products;
```

---

## Filtering — WHERE

```sql
-- Comparison operators
SELECT * FROM Products WHERE Price > 100;
SELECT * FROM Products WHERE Price BETWEEN 50 AND 200;
SELECT * FROM Products WHERE Name = 'Laptop';
SELECT * FROM Products WHERE CategoryId IN (1, 2, 3);

-- Pattern matching
SELECT * FROM Products WHERE Name LIKE 'Lap%';      -- Starts with "Lap"
SELECT * FROM Products WHERE Name LIKE '%top';       -- Ends with "top"
SELECT * FROM Products WHERE Name LIKE '%pro%';      -- Contains "pro"

-- NULL checks
SELECT * FROM Products WHERE DeletedAt IS NULL;
SELECT * FROM Products WHERE Description IS NOT NULL;

-- Logical operators
SELECT * FROM Products
WHERE Price > 100 AND CategoryId = 1;

SELECT * FROM Products
WHERE Price < 10 OR CategoryId = 5;

SELECT * FROM Products
WHERE NOT (CategoryId = 3);
```

---

## Sorting — ORDER BY

```sql
-- Ascending (default)
SELECT * FROM Products ORDER BY Name;

-- Descending
SELECT * FROM Products ORDER BY Price DESC;

-- Multiple columns
SELECT * FROM Products ORDER BY CategoryId ASC, Price DESC;

-- By expression
SELECT * FROM Products ORDER BY (Price * Quantity) DESC;
```

---

## Aggregation — GROUP BY

```sql
-- Count
SELECT CategoryId, COUNT(*) AS ProductCount
FROM Products
GROUP BY CategoryId;

-- Sum, Average, Min, Max
SELECT
    CategoryId,
    COUNT(*) AS Total,
    SUM(Price) AS TotalValue,
    AVG(Price) AS AvgPrice,
    MIN(Price) AS Cheapest,
    MAX(Price) AS MostExpensive
FROM Products
GROUP BY CategoryId;

-- Filter groups with HAVING
SELECT CategoryId, COUNT(*) AS ProductCount
FROM Products
GROUP BY CategoryId
HAVING COUNT(*) > 10;   -- Only categories with 10+ products
```

---

## Joins — Combining Tables

```sql
-- INNER JOIN: only matching rows from both tables
SELECT o.Id, o.OrderDate, c.Name AS CustomerName
FROM Orders o
INNER JOIN Customers c ON c.Id = o.CustomerId;

-- LEFT JOIN: all rows from left table, matching from right
SELECT p.Name, c.Name AS CategoryName
FROM Products p
LEFT JOIN Categories c ON c.Id = p.CategoryId;
-- Products without a category still appear (CategoryName = NULL)

-- RIGHT JOIN: all rows from right table
SELECT p.Name, c.Name AS CategoryName
FROM Products p
RIGHT JOIN Categories c ON c.Id = p.CategoryId;
-- Categories without products still appear

-- Multiple JOINs
SELECT
    o.Id AS OrderId,
    c.Name AS Customer,
    p.Name AS Product,
    oi.Quantity,
    oi.Price
FROM Orders o
INNER JOIN Customers c ON c.Id = o.CustomerId
INNER JOIN OrderItems oi ON oi.OrderId = o.Id
INNER JOIN Products p ON p.Id = oi.ProductId
WHERE o.OrderDate > '2024-01-01';
```

```
INNER JOIN:  Only matching rows     (A ∩ B)
LEFT JOIN:   All left + matching    (A + A∩B)
RIGHT JOIN:  All right + matching   (A∩B + B)
FULL JOIN:   All from both          (A + B)
```

---

## Subqueries

```sql
-- Subquery in WHERE
SELECT * FROM Products
WHERE Price > (SELECT AVG(Price) FROM Products);

-- Subquery in FROM
SELECT CategoryName, AvgPrice
FROM (
    SELECT c.Name AS CategoryName, AVG(p.Price) AS AvgPrice
    FROM Products p
    JOIN Categories c ON c.Id = p.CategoryId
    GROUP BY c.Name
) AS CategoryStats
WHERE AvgPrice > 100;

-- EXISTS
SELECT * FROM Customers c
WHERE EXISTS (
    SELECT 1 FROM Orders o WHERE o.CustomerId = c.Id
);
```

---

## Common Table Expressions (CTEs)

```sql
-- Named temporary result set
WITH ExpensiveProducts AS (
    SELECT Id, Name, Price, CategoryId
    FROM Products
    WHERE Price > 500
)
SELECT ep.Name, c.Name AS Category
FROM ExpensiveProducts ep
JOIN Categories c ON c.Id = ep.CategoryId;

-- Multiple CTEs
WITH
OrderTotals AS (
    SELECT OrderId, SUM(Price * Quantity) AS Total
    FROM OrderItems
    GROUP BY OrderId
),
HighValueOrders AS (
    SELECT * FROM OrderTotals WHERE Total > 1000
)
SELECT o.Id, c.Name, hvo.Total
FROM HighValueOrders hvo
JOIN Orders o ON o.Id = hvo.OrderId
JOIN Customers c ON c.Id = o.CustomerId;
```

---

## Window Functions

```sql
-- ROW_NUMBER: sequential numbering
SELECT
    Name, Price, CategoryId,
    ROW_NUMBER() OVER (ORDER BY Price DESC) AS Rank
FROM Products;

-- ROW_NUMBER partitioned
SELECT
    Name, Price, CategoryId,
    ROW_NUMBER() OVER (PARTITION BY CategoryId ORDER BY Price DESC) AS RankInCategory
FROM Products;

-- Running total
SELECT
    OrderDate,
    TotalAmount,
    SUM(TotalAmount) OVER (ORDER BY OrderDate) AS RunningTotal
FROM Orders;

-- RANK and DENSE_RANK
SELECT
    Name, Price,
    RANK() OVER (ORDER BY Price DESC) AS Rank,          -- Gaps after ties
    DENSE_RANK() OVER (ORDER BY Price DESC) AS DenseRank -- No gaps
FROM Products;
```

---

## EF Core Equivalents

| SQL                          | EF Core LINQ                                      |
|-----------------------------|---------------------------------------------------|
| `SELECT * FROM Products`    | `_context.Products.ToListAsync()`                 |
| `WHERE Price > 100`         | `.Where(p => p.Price > 100)`                      |
| `ORDER BY Name`             | `.OrderBy(p => p.Name)`                           |
| `TOP 10`                    | `.Take(10)`                                       |
| `SKIP 20`                   | `.Skip(20)`                                       |
| `COUNT(*)`                  | `.CountAsync()`                                   |
| `SUM(Price)`                | `.SumAsync(p => p.Price)`                         |
| `GROUP BY`                  | `.GroupBy(p => p.CategoryId)`                     |
| `INNER JOIN`                | `.Include()` or `.Join()`                         |
| `LEFT JOIN`                 | `.GroupJoin()` or navigation properties            |
| `DISTINCT`                  | `.Distinct()`                                     |
| `LIKE '%text%'`             | `.Where(p => p.Name.Contains("text"))`            |
| `IS NULL`                   | `.Where(p => p.Value == null)`                    |
| `IN (1, 2, 3)`             | `.Where(p => ids.Contains(p.Id))`                 |

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| SELECT                     | Read data from tables                            |
| INSERT / UPDATE / DELETE   | Create, modify, remove data                      |
| WHERE                      | Filter rows                                      |
| JOIN                       | Combine data from multiple tables                |
| GROUP BY / HAVING          | Aggregate data, filter groups                    |
| ORDER BY                   | Sort results                                     |
| Subqueries                 | Queries inside queries                           |
| CTEs                       | Named temporary result sets (WITH clause)        |
| Window functions           | ROW_NUMBER, RANK, running totals                 |
| Indexes                    | Speed up WHERE, JOIN, ORDER BY operations        |
