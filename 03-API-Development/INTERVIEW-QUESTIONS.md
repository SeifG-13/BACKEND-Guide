# API Development — Interview Questions

## REST

**Q: What makes an API RESTful?**
> REST follows 6 constraints: Client-Server separation, Stateless (no server sessions), Cacheable responses, Uniform Interface (consistent URLs + HTTP methods), Layered System, and optional Code on Demand. Resources are identified by URLs, manipulated via HTTP methods, with proper status codes.

**Q: What is the difference between PUT and PATCH?**
> PUT replaces the entire resource (send all fields). PATCH partially updates (send only changed fields). PUT is idempotent (same result every time). PATCH may or may not be idempotent depending on implementation.

**Q: What does idempotent mean? Which HTTP methods are idempotent?**
> Idempotent means calling the same request multiple times has the same effect as calling it once. GET, PUT, DELETE, HEAD, OPTIONS are idempotent. POST and PATCH are NOT idempotent (POST creates a new resource each time).

## Minimal APIs vs Controllers

**Q: When would you choose Minimal APIs over Controllers?**
> Minimal APIs for simple microservices, quick prototypes, and lightweight endpoints with less ceremony. Controllers for complex APIs needing filters, model binding attributes, versioning, and better organization. Carter brings controller-like grouping to minimal APIs.

**Q: What is Carter?**
> A library that organizes Minimal APIs into modules (similar to controllers). Each module implements `ICarterModule` and groups related endpoints with `AddRoutes`. It adds structure without the overhead of full controllers.

## Validation

**Q: How does `[ApiController]` handle model validation?**
> It automatically returns 400 Bad Request with validation errors if `ModelState.IsValid` is false — you don't need to check manually. It uses Data Annotations (`[Required]`, `[Range]`) or FluentValidation.

**Q: What is FluentValidation and why use it over Data Annotations?**
> FluentValidation defines rules in separate validator classes using a fluent API. Advantages: keeps models clean, supports complex rules (conditional, cross-field), better testability, DI support. Data Annotations are simpler but limited.

## API Versioning

**Q: What are the common API versioning strategies?**
> URL path (`/api/v1/products`), Query string (`?api-version=1`), HTTP header (`X-Api-Version: 1`), Media type (`Accept: application/json;v=1`). URL path is most common and explicit. Header-based keeps URLs clean.

## Swagger / OpenAPI

**Q: What is the difference between Swagger and OpenAPI?**
> OpenAPI is the specification (standard for describing APIs). Swagger is a set of tools (Swagger UI, Swagger Editor) that implements the OpenAPI spec. In .NET, `Swashbuckle` generates the OpenAPI spec and Swagger UI automatically.

## Filters

**Q: What are Action Filters and what is their execution order?**
> Filters run code before/after specific pipeline stages. Order: Authorization filters → Resource filters → Action filters → Exception filters → Result filters. They're used for cross-cutting concerns like logging, validation, caching, and error handling.

**Q: What is the difference between middleware and filters?**
> Middleware runs on every request in the pipeline (broad). Filters run only on controller actions (targeted). Middleware has access to raw HttpContext. Filters have access to MVC-specific context (ActionContext, model binding results).

## Response Formatting

**Q: What is content negotiation?**
> The process of selecting the best response format based on the client's `Accept` header. Client sends `Accept: application/json` → JSON response. `Accept: application/xml` → XML response. The server matches the client's preference against supported formatters.

**Q: What is ProblemDetails?**
> An RFC 7807 standard for API error responses. ASP.NET Core's `[ApiController]` returns ProblemDetails automatically for errors. Contains: `type`, `title`, `status`, `detail`, `instance`. Provides consistent, machine-readable error format.
