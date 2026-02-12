# ASP.NET Core Basics — Interview Questions

## Application Startup

**Q: Explain the ASP.NET Core startup flow.**
> `WebApplication.CreateBuilder()` creates a host builder. Services are registered in the DI container. `builder.Build()` creates the app. Middleware is configured in order. `app.Run()` starts the Kestrel web server. The order is: Builder → Services → Build → Middleware → Run.

**Q: What is the difference between `builder.Services` and `app.Use`?**
> `builder.Services` registers dependencies in the DI container (what's available). `app.Use` configures the middleware pipeline (how requests are processed). Services are resolved at runtime; middleware runs on every request.

## Middleware

**Q: What is middleware and why does order matter?**
> Middleware are components that handle HTTP requests in a pipeline. Each middleware can process the request, call `next()` to pass to the next middleware, then process the response on the way back. Order matters because each middleware only sees what previous middleware has done — e.g., `UseAuthentication` must come before `UseAuthorization`.

**Q: What is the difference between `app.Use`, `app.Map`, and `app.Run`?**
> `Use` adds middleware that can call `next()` to continue the pipeline. `Run` is terminal — it doesn't call `next()`. `Map` branches the pipeline based on a path prefix. `UseWhen` conditionally branches.

**Q: How do you create custom middleware?**
> Either inline with `app.Use(async (context, next) => { ... })` or as a class with `InvokeAsync(HttpContext context, RequestDelegate next)` method registered via `app.UseMiddleware<T>()`.

## Routing & Controllers

**Q: What does `[ApiController]` attribute do?**
> It enables: automatic model validation (returns 400 for invalid models), automatic `[FromBody]` binding for complex types, automatic `ProblemDetails` error responses, and requires attribute routing.

**Q: Explain attribute routing vs conventional routing.**
> Attribute routing uses `[Route]`, `[HttpGet]` directly on controllers/actions — explicit and common for APIs. Conventional routing uses `MapControllerRoute` with URL templates — common for MVC web apps. APIs should always use attribute routing.

**Q: What are route constraints?**
> They validate route parameters: `{id:int}` (must be integer), `{name:minlength(3)}`, `{id:range(1,100)}`. They filter route matching — if the constraint fails, the route doesn't match (404).

## Configuration

**Q: What is the configuration hierarchy in ASP.NET Core?**
> From lowest to highest priority: `appsettings.json` → `appsettings.{Environment}.json` → User Secrets (dev) → Environment Variables → Command-line arguments. Later sources override earlier ones.

**Q: What is the Options pattern?**
> A strongly-typed way to read configuration: `Configure<T>(section)` binds config to a class. Injected via `IOptions<T>` (singleton, read once), `IOptionsSnapshot<T>` (scoped, reloads per request), or `IOptionsMonitor<T>` (singleton, detects changes).

## Environments

**Q: How does ASP.NET Core determine the environment?**
> Via the `ASPNETCORE_ENVIRONMENT` variable. Common values: Development, Staging, Production. It controls which `appsettings.{env}.json` is loaded, whether developer exception pages are shown, and other environment-specific behavior.

## Architecture Patterns

**Q: What is the difference between MVC and Web API in ASP.NET Core?**
> Both use controllers and routing. MVC returns Views (HTML with Razor). Web API returns data (JSON/XML) with `[ApiController]`. In ASP.NET Core, they share the same framework — the difference is whether you return `View()` or `Ok(data)`.

**Q: What is Kestrel?**
> Kestrel is ASP.NET Core's built-in, cross-platform web server. It handles HTTP requests directly. In production, it's typically placed behind a reverse proxy (Nginx, IIS) for SSL termination, load balancing, and static files.
