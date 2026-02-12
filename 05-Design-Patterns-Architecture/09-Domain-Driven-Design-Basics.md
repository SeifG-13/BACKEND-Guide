# Domain-Driven Design Basics (DDD)

## What Is DDD?

Domain-Driven Design is an approach to software development that focuses on **modeling the business domain** accurately in code. The code should reflect how the business actually works, using the same language that domain experts use.

```
Traditional approach:
  Developer thinks in: tables, rows, CRUD, HTTP methods

DDD approach:
  Developer thinks in: business processes, rules, events
  "An Order is placed" not "INSERT INTO Orders"
  "A Product is discontinued" not "UPDATE Products SET IsActive = 0"
```

---

## Core Concepts

### Ubiquitous Language

The team (developers + business experts) uses the **same vocabulary** everywhere — in code, conversations, documentation:

```
Business says:    "Customer places an order"
Code says:        customer.PlaceOrder(cart)          ✅ Same language

Business says:    "Customer places an order"
Code says:        orderService.Insert(orderDto)      ❌ Technical jargon
```

```csharp
// ❌ Technical naming
public class OrderService
{
    public void InsertOrder(OrderDto dto) { }
    public void UpdateOrderStatus(int id, int status) { }
}

// ✅ Ubiquitous language
public class Order
{
    public void Place() { }
    public void Ship() { }
    public void Cancel(string reason) { }
    public void Refund() { }
}
```

---

### Entities

Objects with a **unique identity** that persists over time. Two entities with the same data but different IDs are different objects.

```csharp
public class Customer
{
    public Guid Id { get; private set; }           // Identity
    public string Name { get; private set; }
    public Email Email { get; private set; }       // Value Object
    public Address ShippingAddress { get; private set; }

    // Behavior, not just data
    public void UpdateEmail(Email newEmail)
    {
        if (newEmail == Email) return;
        Email = newEmail;
        AddDomainEvent(new CustomerEmailChangedEvent(Id, newEmail));
    }

    public void Relocate(Address newAddress)
    {
        ShippingAddress = newAddress;
    }
}
```

---

### Value Objects

Objects defined by their **attributes**, not by identity. Two value objects with the same data are equal.

```csharp
public record Email
{
    public string Value { get; }

    public Email(string value)
    {
        if (string.IsNullOrWhiteSpace(value) || !value.Contains('@'))
            throw new DomainException("Invalid email address");
        Value = value.ToLower().Trim();
    }

    public override string ToString() => Value;
}

public record Money(decimal Amount, string Currency)
{
    public Money Add(Money other)
    {
        if (Currency != other.Currency)
            throw new DomainException("Cannot add different currencies");
        return this with { Amount = Amount + other.Amount };
    }

    public Money Multiply(int factor) => this with { Amount = Amount * factor };

    public bool IsPositive => Amount > 0;
}

public record Address(string Street, string City, string State, string ZipCode, string Country);

public record DateRange(DateTime Start, DateTime End)
{
    public DateRange
    {
        if (End <= Start)
            throw new DomainException("End date must be after start date");
    }

    public int DurationInDays => (End - Start).Days;
    public bool Contains(DateTime date) => date >= Start && date <= End;
}
```

**Entity vs Value Object:**
| Aspect    | Entity                          | Value Object                  |
|----------|----------------------------------|-------------------------------|
| Identity  | Has unique Id                   | Identified by attributes       |
| Equality  | Same Id = same entity           | Same values = same object     |
| Mutable?  | Yes (through methods)           | Immutable (create new instead)|
| Example   | Customer, Order, Product        | Email, Money, Address          |

---

### Aggregates & Aggregate Roots

An Aggregate is a **cluster of related entities** treated as a single unit. The Aggregate Root is the entry point — all access goes through it.

```csharp
// Order is the Aggregate Root
// OrderItem is part of the Order aggregate
// You NEVER access OrderItem directly — always through Order

public class Order  // ← Aggregate Root
{
    public int Id { get; private set; }
    public OrderStatus Status { get; private set; }
    public Money Total { get; private set; }

    private readonly List<OrderItem> _items = new();
    public IReadOnlyCollection<OrderItem> Items => _items.AsReadOnly();

    // All modifications go through the root
    public void AddItem(Product product, int quantity)
    {
        if (Status != OrderStatus.Draft)
            throw new DomainException("Can only add items to draft orders");

        var existingItem = _items.FirstOrDefault(i => i.ProductId == product.Id);
        if (existingItem is not null)
            existingItem.IncreaseQuantity(quantity);
        else
            _items.Add(new OrderItem(product.Id, product.Price, quantity));

        RecalculateTotal();
    }

    public void Place()
    {
        if (!_items.Any())
            throw new DomainException("Cannot place empty order");
        if (Status != OrderStatus.Draft)
            throw new DomainException("Order is already placed");

        Status = OrderStatus.Placed;
        AddDomainEvent(new OrderPlacedEvent(Id, Total));
    }

    private void RecalculateTotal()
    {
        Total = _items.Aggregate(
            Money.USD(0),
            (sum, item) => sum.Add(item.Subtotal));
    }
}

// OrderItem belongs to the Order aggregate — no independent access
public class OrderItem
{
    public int ProductId { get; private set; }
    public Money Price { get; private set; }
    public int Quantity { get; private set; }
    public Money Subtotal => Price.Multiply(Quantity);

    internal OrderItem(int productId, Money price, int quantity)
    {
        ProductId = productId;
        Price = price;
        Quantity = quantity;
    }

    internal void IncreaseQuantity(int amount) => Quantity += amount;
}
```

**Aggregate Rules:**
1. Only the Aggregate Root has a repository
2. External objects reference the aggregate by its root ID only
3. All business rules are enforced within the aggregate
4. Transactions don't cross aggregate boundaries

---

### Domain Events

Something significant that happened in the domain:

```csharp
public interface IDomainEvent
{
    DateTime OccurredAt { get; }
}

public record OrderPlacedEvent(int OrderId, Money Total) : IDomainEvent
{
    public DateTime OccurredAt { get; } = DateTime.UtcNow;
}

public record CustomerRegisteredEvent(Guid CustomerId, Email Email) : IDomainEvent
{
    public DateTime OccurredAt { get; } = DateTime.UtcNow;
}

// Base entity with domain events
public abstract class BaseEntity
{
    private readonly List<IDomainEvent> _domainEvents = new();
    public IReadOnlyCollection<IDomainEvent> DomainEvents => _domainEvents.AsReadOnly();

    protected void AddDomainEvent(IDomainEvent domainEvent) => _domainEvents.Add(domainEvent);
    public void ClearDomainEvents() => _domainEvents.Clear();
}
```

---

### Repositories (DDD Style)

In DDD, repositories are defined **per aggregate root**, not per table:

```csharp
// ✅ DDD: one repository per aggregate root
public interface IOrderRepository
{
    Task<Order?> GetByIdAsync(int id);
    Task AddAsync(Order order);
    void Update(Order order);
}

// ❌ Non-DDD: repository per entity (including non-root entities)
public interface IOrderItemRepository { } // OrderItem is not a root!
```

---

### Bounded Contexts

Large systems are split into **bounded contexts** — each has its own model of the domain:

```
E-Commerce System
├── Sales Context          ← Product has: Name, Price, Discount
├── Inventory Context      ← Product has: SKU, StockLevel, Warehouse
├── Shipping Context       ← Product has: Weight, Dimensions, ShippingClass
└── Billing Context        ← Product has: TaxCategory, Price, InvoiceId

Same "Product" concept, different model in each context
```

---

## DDD vs Traditional CRUD

| Traditional CRUD                    | DDD Approach                          |
|------------------------------------|---------------------------------------|
| Anemic entities (just data)        | Rich entities (data + behavior)       |
| Logic in services                  | Logic in domain objects               |
| Generic repositories               | Repository per aggregate root         |
| Technical language in code         | Ubiquitous language                   |
| Think in tables and CRUD           | Think in business processes           |

---

## When to Use DDD

| Use DDD When                         | Don't Use When                      |
|--------------------------------------|-------------------------------------|
| Complex business rules               | Simple CRUD application             |
| Many entities with interactions      | Data entry / reporting app          |
| Domain experts available             | Small project, small team           |
| Long-lived project                   | Prototype / throwaway code          |
| Business logic > technical logic     | Technical infrastructure project    |

---

## Summary

| Concept            | Description                                           |
|-------------------|-------------------------------------------------------|
| Ubiquitous Language | Same vocabulary in code and business conversations  |
| Entity             | Object with unique identity                          |
| Value Object       | Immutable object defined by its attributes           |
| Aggregate          | Cluster of entities treated as a unit                |
| Aggregate Root     | Entry point to an aggregate                          |
| Domain Event       | Record of something significant that happened        |
| Repository         | One per aggregate root                               |
| Bounded Context    | Separate model per business subdomain                |
