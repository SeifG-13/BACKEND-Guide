# CSRF (Cross-Site Request Forgery) Protection

## What Is CSRF?

CSRF tricks a user's browser into making **unwanted requests** to a site where they're authenticated. The browser automatically sends cookies, so the server thinks the request is legitimate.

```
1. User logs into bank.com (auth cookie stored)
2. User visits evil.com
3. evil.com has: <form action="bank.com/transfer" method="POST">
4. Form auto-submits with user's bank.com cookies
5. Bank processes the transfer — user didn't intend this!
```

---

## When Is CSRF a Risk?

| Auth Method     | CSRF Risk | Why                                           |
|----------------|-----------|-----------------------------------------------|
| Cookies         | HIGH      | Browser sends cookies automatically           |
| JWT in header   | LOW       | JS must explicitly attach the token           |
| API Key         | LOW       | Manually attached to requests                 |

**CSRF is primarily a concern for cookie-based authentication.**

---

## Anti-Forgery Tokens (ASP.NET Core)

ASP.NET Core provides built-in CSRF protection using anti-forgery tokens:

### How It Works

```
1. Server generates a unique token pair:
   - Cookie token (sent as cookie)
   - Request token (sent in form/header)

2. Client sends BOTH with the request

3. Server validates that both tokens match

4. Attacker can't forge the request because:
   - They can send the cookie (browser does it)
   - But they can't read/generate the request token (same-origin policy)
```

### Setup

```csharp
// Program.cs
builder.Services.AddAntiforgery(options =>
{
    options.HeaderName = "X-XSRF-TOKEN";      // Token in this header
    options.Cookie.Name = "XSRF-TOKEN";       // Cookie name
    options.Cookie.HttpOnly = false;           // JS needs to read this
    options.Cookie.SameSite = SameSiteMode.Strict;
    options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
});
```

### Generate Token for SPA Clients

```csharp
// Endpoint that returns the anti-forgery token
[HttpGet("antiforgery/token")]
public IActionResult GetAntiForgeryToken(
    [FromServices] IAntiforgery antiforgery)
{
    var tokens = antiforgery.GetAndStoreTokens(HttpContext);

    // Set the token as a cookie that JS can read
    Response.Cookies.Append("XSRF-TOKEN", tokens.RequestToken!, new CookieOptions
    {
        HttpOnly = false,     // JS must be able to read this
        Secure = true,
        SameSite = SameSiteMode.Strict
    });

    return Ok();
}
```

### Validate Token on Endpoints

```csharp
// MVC: Use [ValidateAntiForgeryToken]
[ValidateAntiForgeryToken]
[HttpPost]
public async Task<IActionResult> Transfer(TransferRequest request)
{
    // Only processes if anti-forgery token is valid
    return Ok();
}

// Apply globally to all POST/PUT/DELETE
[AutoValidateAntiforgeryToken]
[ApiController]
[Route("api/[controller]")]
public class PaymentsController : ControllerBase { }
```

### Frontend: Send Token with Requests

```javascript
// JavaScript (SPA)
// Read token from cookie
const token = document.cookie
  .split('; ')
  .find(row => row.startsWith('XSRF-TOKEN='))
  ?.split('=')[1];

// Send it in the header
fetch('/api/payments/transfer', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'X-XSRF-TOKEN': token  // Anti-forgery token
  },
  credentials: 'include',  // Send cookies
  body: JSON.stringify({ amount: 100, to: 'account123' })
});
```

---

## SameSite Cookies (Modern Protection)

The `SameSite` cookie attribute is the modern defense against CSRF:

```csharp
options.Cookie.SameSite = SameSiteMode.Strict;
// Cookie is NEVER sent on cross-site requests
// Strongest CSRF protection
// Downside: cookie not sent when following links from other sites

options.Cookie.SameSite = SameSiteMode.Lax;
// Cookie sent on top-level navigations (GET links) but NOT on POST/forms
// Good balance between security and usability
// DEFAULT in modern browsers

options.Cookie.SameSite = SameSiteMode.None;
// Cookie sent on ALL cross-site requests
// Requires Secure=true (HTTPS only)
// Use only when cross-site requests are needed (embedded iframes, OAuth)
```

| SameSite Value | Cross-Site GET | Cross-Site POST | CSRF Protection |
|---------------|----------------|-----------------|-----------------|
| Strict         | Blocked       | Blocked         | Strongest       |
| Lax            | Allowed       | Blocked         | Good            |
| None           | Allowed       | Allowed         | None            |

---

## JWT APIs — CSRF Not Needed (Usually)

If your API uses **JWT in the Authorization header** (not cookies), CSRF is not a risk:

```csharp
// ✅ JWT in header — CSRF safe (JS must explicitly attach)
fetch('/api/products', {
  headers: {
    'Authorization': 'Bearer eyJhbGciOi...'  // Manually attached
  }
});
// Attacker's site can't add this header to cross-origin requests
```

```csharp
// ⚠️ JWT in cookie — CSRF IS a risk
// If you store JWT in a cookie, treat it like cookie auth
// and implement CSRF protection
```

---

## Double Submit Cookie Pattern

An alternative CSRF protection pattern:

```csharp
// Middleware: set a CSRF token cookie
app.Use(async (context, next) =>
{
    if (!context.Request.Cookies.ContainsKey("CSRF-TOKEN"))
    {
        var token = Convert.ToBase64String(RandomNumberGenerator.GetBytes(32));
        context.Response.Cookies.Append("CSRF-TOKEN", token, new CookieOptions
        {
            HttpOnly = false,   // JS can read
            Secure = true,
            SameSite = SameSiteMode.Strict
        });
    }
    await next();
});

// Validation filter
public class CsrfValidationFilter : IEndpointFilter
{
    public async ValueTask<object?> InvokeAsync(
        EndpointFilterInvocationContext context,
        EndpointFilterDelegate next)
    {
        var httpContext = context.HttpContext;

        if (HttpMethods.IsPost(httpContext.Request.Method) ||
            HttpMethods.IsPut(httpContext.Request.Method) ||
            HttpMethods.IsDelete(httpContext.Request.Method))
        {
            var cookieToken = httpContext.Request.Cookies["CSRF-TOKEN"];
            var headerToken = httpContext.Request.Headers["X-CSRF-TOKEN"].FirstOrDefault();

            if (string.IsNullOrEmpty(cookieToken) ||
                string.IsNullOrEmpty(headerToken) ||
                cookieToken != headerToken)
            {
                return Results.StatusCode(StatusCodes.Status403Forbidden);
            }
        }

        return await next(context);
    }
}
```

---

## Summary

| Protection                  | When to Use                                  |
|----------------------------|----------------------------------------------|
| Anti-forgery tokens         | Cookie-based auth with MVC/Razor            |
| SameSite=Strict/Lax         | All cookie-based auth (modern browsers)     |
| X-XSRF-TOKEN header         | SPAs with cookie auth                       |
| Double submit cookie         | Alternative to framework anti-forgery       |
| JWT in Authorization header  | No CSRF protection needed                  |
| JWT in cookie                | CSRF protection IS needed                   |

| Key Rule                                                              |
|----------------------------------------------------------------------|
| Cookie auth = CSRF protection required                                |
| JWT in header = CSRF safe                                             |
| Always set `SameSite=Strict` or `Lax` on auth cookies                |
| Use `[ValidateAntiForgeryToken]` for cookie-auth form submissions     |
