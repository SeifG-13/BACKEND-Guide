# Design Patterns & Architecture — Interview Questions

## Repository Pattern

**Q: What is the Repository pattern and why use it?**
> Repository abstracts data access behind an interface. Benefits: testability (mock the repo), swappable data source (EF to Dapper), separation of concerns. Critics argue DbContext already IS a repository/UoW — adding another layer is over-engineering for simple apps.

**Q: What is the Generic Repository anti-pattern?**
> A single `IRepository<T>` with CRUD methods for all entities. Problem: leaks persistence concerns (IQueryable), forces same interface on all entities (not all need Delete). Better: specific repositories per aggregate root with domain-meaningful methods.

## Unit of Work

**Q: What is the Unit of Work pattern?**
> Tracks all changes during a business transaction and commits them atomically with a single `SaveChanges()`. EF Core's DbContext is already a Unit of Work. The explicit pattern wraps multiple repositories to coordinate a single transaction.

## CQRS

**Q: What is CQRS and when would you use it?**
> Command Query Responsibility Segregation separates read and write models. Commands change state (no return value). Queries return data (no side effects). Use when read/write needs differ significantly — e.g., complex write domain but simple read views. Overkill for basic CRUD.

**Q: Does CQRS require separate databases?**
> No. CQRS can use the same database with different models/queries for reads vs writes. Separate databases (event sourcing + read projections) is an advanced option for high-scale scenarios, not a requirement.

## MediatR

**Q: What is MediatR and how does it work?**
> An in-process mediator that decouples request senders from handlers. Send a `IRequest<T>` → MediatR routes to the corresponding `IRequestHandler<TRequest, TResponse>`. Also supports notifications (one-to-many) and pipeline behaviors (cross-cutting concerns).

**Q: What are MediatR Pipeline Behaviors?**
> Middleware for MediatR requests. They wrap handler execution: `IPipelineBehavior<TRequest, TResponse>`. Common uses: validation (run FluentValidation before handler), logging, performance monitoring, transaction management. They run in registration order.

## Clean Architecture

**Q: Explain Clean Architecture and its dependency rule.**
> Concentric layers: Domain (center) → Application → Infrastructure → Presentation (outer). The dependency rule: inner layers NEVER reference outer layers. Domain has zero dependencies. Infrastructure implements interfaces defined in Application. This makes the core testable and independent of frameworks.

**Q: What goes in each layer of Clean Architecture?**
> Domain: entities, value objects, domain events, repository interfaces. Application: use cases (handlers), DTOs, validation, service interfaces. Infrastructure: EF Core, email, file storage, external APIs (implements interfaces). Presentation: controllers, middleware, API configuration.

## Vertical Slice Architecture

**Q: What is Vertical Slice Architecture and how does it differ from Clean Architecture?**
> Vertical Slice organizes by feature (all layers in one folder) vs Clean Architecture's horizontal layers. Each feature (CreateProduct, GetOrders) contains its own handler, validator, and endpoint. Benefits: changes to one feature don't affect others, less abstraction, easier to understand. Trade-off: potential code duplication.

## DDD

**Q: What is an Aggregate Root?**
> The entry point entity of an aggregate (cluster of related entities). External code can only reference the root, not internal entities. Example: `Order` is the aggregate root; `OrderItem` is only accessed through `Order`. This ensures invariants are enforced by the root.

**Q: What is the difference between an Entity and a Value Object?**
> Entity has a unique identity (ID) — two entities with the same properties are different if IDs differ. Value Object has no identity — two value objects with the same properties are equal. Entity: `User(Id=1)`. Value Object: `Money(100, "USD")`.

**Q: What are Domain Events?**
> Events raised when something significant happens in the domain: `OrderPlaced`, `PaymentReceived`. They enable loose coupling — the Order aggregate raises the event, other parts of the system react (send email, update inventory) without the Order knowing about them.

## General

**Q: How do you choose between Clean Architecture and Vertical Slices?**
> Clean Architecture for large teams with clear layer ownership, complex domains, and strict boundaries. Vertical Slices for rapid development, feature-focused teams, and when features are independent. Many projects combine both — Clean Architecture layers with feature-organized Application layer.
