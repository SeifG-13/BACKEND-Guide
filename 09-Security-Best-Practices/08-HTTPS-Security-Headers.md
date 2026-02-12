# HTTPS and Security Headers

## Why HTTPS?

HTTPS encrypts all data between client and server using TLS, preventing:
- **Eavesdropping** — attackers can't read passwords, tokens, or data
- **Man-in-the-middle** — attackers can't modify data in transit
- **Cookie theft** — secure cookies require HTTPS

---

## Enforcing HTTPS in ASP.NET Core

### Redirect HTTP to HTTPS

```csharp
// Program.cs
var app = builder.Build();

if (!app.Environment.IsDevelopment())
{
    app.UseHsts();              // Add Strict-Transport-Security header
}

app.UseHttpsRedirection();      // Redirect HTTP → HTTPS
app.UseAuthentication();
app.UseAuthorization();
```

### Configure HTTPS Redirection

```csharp
builder.Services.AddHttpsRedirection(options =>
{
    options.RedirectStatusCode = StatusCodes.Status307TemporaryRedirect;
    options.HttpsPort = 443;
});
```

### HSTS (HTTP Strict Transport Security)

Tells browsers to **always use HTTPS** for your domain:

```csharp
builder.Services.AddHsts(options =>
{
    options.MaxAge = TimeSpan.FromDays(365);     // Remember for 1 year
    options.IncludeSubDomains = true;            // Apply to all subdomains
    options.Preload = true;                      // Allow HSTS preload list
});
```

```
Response Header:
  Strict-Transport-Security: max-age=31536000; includeSubDomains; preload

Effect: Browser will NEVER make HTTP requests to this domain for 1 year
```

---

## Security Headers Middleware

### All Essential Headers

```csharp
// Middleware to add security headers
app.Use(async (context, next) =>
{
    var headers = context.Response.Headers;

    // Prevent MIME type sniffing
    headers.Append("X-Content-Type-Options", "nosniff");

    // Prevent clickjacking (page can't be embedded in iframe)
    headers.Append("X-Frame-Options", "DENY");

    // Content Security Policy
    headers.Append("Content-Security-Policy",
        "default-src 'self'; " +
        "script-src 'self'; " +
        "style-src 'self' 'unsafe-inline'; " +
        "img-src 'self' data: https:; " +
        "font-src 'self'; " +
        "frame-ancestors 'none'");

    // Referrer Policy — don't leak URLs to other sites
    headers.Append("Referrer-Policy", "strict-origin-when-cross-origin");

    // Permissions Policy — disable unused browser features
    headers.Append("Permissions-Policy",
        "camera=(), microphone=(), geolocation=(), payment=()");

    // Remove server identification
    headers.Remove("Server");
    headers.Remove("X-Powered-By");

    await next();
});
```

### Using a NuGet Package

```bash
dotnet add package NWebsec.AspNetCore.Middleware
```

```csharp
app.UseXContentTypeOptions();           // X-Content-Type-Options: nosniff
app.UseXfo(options => options.Deny());  // X-Frame-Options: DENY
app.UseReferrerPolicy(options =>
    options.StrictOriginWhenCrossOrigin());
app.UseXXssProtection(options => options.EnabledWithBlockMode());
app.UseCsp(options => options
    .DefaultSources(s => s.Self())
    .ScriptSources(s => s.Self())
    .StyleSources(s => s.Self().UnsafeInline())
    .ImageSources(s => s.Self().CustomSources("data:", "https:"))
    .FrameAncestors(s => s.None()));
```

---

## Security Headers Explained

### X-Content-Type-Options

```
X-Content-Type-Options: nosniff

Prevents: Browser "guessing" file types (MIME sniffing)
Attack:   Upload malicious.html as image.jpg → browser executes as HTML
```

### X-Frame-Options

```
X-Frame-Options: DENY           → Can't be embedded in any iframe
X-Frame-Options: SAMEORIGIN     → Only same-origin iframes allowed

Prevents: Clickjacking — invisible iframe overlaying a legit site
```

### Content-Security-Policy (CSP)

```
Content-Security-Policy: default-src 'self'; script-src 'self'

Prevents: XSS by controlling which resources can be loaded

Directives:
  default-src    → Fallback for all resource types
  script-src     → Where scripts can be loaded from
  style-src      → Where stylesheets can be loaded from
  img-src        → Where images can be loaded from
  font-src       → Where fonts can be loaded from
  connect-src    → Where AJAX/WebSocket can connect to
  frame-ancestors → Who can embed this page in an iframe
  form-action    → Where forms can submit to
```

### Referrer-Policy

```
Referrer-Policy: strict-origin-when-cross-origin

Controls what URL info is sent when navigating to another site:
  no-referrer              → Send nothing
  same-origin              → Only send referrer for same-origin
  strict-origin            → Send origin only (no path)
  strict-origin-when-cross-origin → Full URL same-origin, origin-only cross-origin
```

### Permissions-Policy

```
Permissions-Policy: camera=(), microphone=(), geolocation=()

Disables browser features your site doesn't need:
  camera=()        → No camera access
  microphone=()    → No microphone access
  geolocation=()   → No location access
  payment=()       → No Payment Request API
```

---

## Remove Server Fingerprinting

Hide information about your server:

```csharp
// Remove default headers that reveal server info
app.Use(async (context, next) =>
{
    context.Response.Headers.Remove("Server");
    context.Response.Headers.Remove("X-Powered-By");
    await next();
});

// Kestrel: disable Server header
builder.WebHost.ConfigureKestrel(options =>
{
    options.AddServerHeader = false;
});
```

---

## Secure Cookies Checklist

```csharp
options.Cookie.HttpOnly = true;                          // No JS access
options.Cookie.SecurePolicy = CookieSecurePolicy.Always; // HTTPS only
options.Cookie.SameSite = SameSiteMode.Strict;           // No cross-site
options.Cookie.Name = "__Host-Auth";                     // Host prefix (strictest)
```

Cookie name prefixes:
```
__Host-   → Requires Secure, Path=/, no Domain (strictest)
__Secure- → Requires Secure flag only
```

---

## API-Specific Headers

For API-only applications:

```csharp
app.Use(async (context, next) =>
{
    // Ensure JSON response type
    if (context.Request.Path.StartsWithSegments("/api"))
    {
        context.Response.Headers.Append("X-Content-Type-Options", "nosniff");
        context.Response.Headers.Append("Cache-Control", "no-store");
        context.Response.Headers.Append("Pragma", "no-cache");
    }
    await next();
});
```

---

## Security Headers Checklist

| Header                          | Value                              | Priority  |
|--------------------------------|------------------------------------|-----------|
| `Strict-Transport-Security`    | `max-age=31536000; includeSubDomains` | Critical |
| `X-Content-Type-Options`       | `nosniff`                          | Critical  |
| `X-Frame-Options`              | `DENY`                             | High      |
| `Content-Security-Policy`      | `default-src 'self'`               | High      |
| `Referrer-Policy`              | `strict-origin-when-cross-origin`  | Medium    |
| `Permissions-Policy`           | `camera=(), microphone=()`         | Medium    |
| Remove `Server`                | (empty)                            | Medium    |
| Remove `X-Powered-By`          | (empty)                            | Medium    |
| `Cache-Control`                | `no-store` (for sensitive data)    | Medium    |

---

## Summary

| Concept                    | Description                                     |
|---------------------------|-------------------------------------------------|
| HTTPS                      | Encrypt all traffic with TLS                   |
| HSTS                       | Force browsers to use HTTPS only               |
| X-Content-Type-Options     | Prevent MIME sniffing                          |
| X-Frame-Options            | Prevent clickjacking                           |
| CSP                        | Control which resources can be loaded          |
| Referrer-Policy            | Control URL leaking to other sites             |
| Permissions-Policy         | Disable unused browser features                |
| Remove Server header       | Don't reveal server technology                 |
| Secure cookies             | HttpOnly + Secure + SameSite                   |
