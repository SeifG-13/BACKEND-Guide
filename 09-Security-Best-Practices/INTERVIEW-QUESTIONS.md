# Security Best Practices — Interview Questions

## CORS

**Q: What is CORS and why is it needed?**
> CORS (Cross-Origin Resource Sharing) is a browser security mechanism that blocks requests from a different origin (domain/port/scheme). Without CORS headers, a frontend on `myapp.com` can't call an API on `api.myapp.com`. The server must explicitly allow origins via `Access-Control-Allow-Origin` headers.

**Q: What is a preflight request?**
> An HTTP OPTIONS request the browser sends before the actual request to check if the server allows the origin, method, and headers. Happens for non-simple requests (custom headers, PUT/DELETE). The server responds with CORS headers, and the browser proceeds or blocks.

## Injection Attacks

**Q: What is SQL injection and how do you prevent it?**
> SQL injection is when user input is concatenated into SQL, allowing attackers to execute arbitrary queries. Prevention: always use parameterized queries. EF Core does this by default. `FromSqlRaw` with `{0}` placeholders is safe. String interpolation in SQL is NEVER safe.

**Q: What is XSS and how do you prevent it?**
> Cross-Site Scripting — attacker injects JavaScript into pages viewed by other users. Prevention: HTML-encode output (Razor does this by default), Content-Security-Policy headers, never use `@Html.Raw(userInput)`, validate/sanitize input, use HttpOnly cookies.

**Q: What is CSRF and how does it differ from XSS?**
> CSRF (Cross-Site Request Forgery) tricks a user's browser into making unwanted requests to a site where they're authenticated. Prevention: anti-forgery tokens, SameSite cookies. XSS executes malicious scripts; CSRF exploits existing authentication. JWT-based APIs are immune to CSRF (no cookies).

## Password Security

**Q: Why should you use BCrypt/Argon2 instead of SHA256 for passwords?**
> SHA256 is a fast hash — attackers can try billions per second. BCrypt/Argon2 are intentionally slow (adjustable work factor), making brute-force attacks impractical. They also include salt automatically, preventing rainbow table attacks. The work factor can be increased as hardware improves.

**Q: What is salting and why is it important?**
> A salt is random data added to the password before hashing. Without salt, identical passwords produce identical hashes (rainbow tables). With salt, each hash is unique even for the same password. BCrypt generates a unique salt per password automatically.

## Rate Limiting

**Q: What are the different rate limiting algorithms?**
> **Fixed Window**: X requests per time window (simple, can burst at window edges). **Sliding Window**: smooths out the window boundary burst. **Token Bucket**: tokens refill at a rate, requests consume tokens (allows controlled bursts). **Concurrency**: limits simultaneous requests.

## HTTPS

**Q: What is HSTS and why is it important?**
> HTTP Strict Transport Security tells browsers to always use HTTPS for the domain. After the first visit, the browser refuses HTTP connections. This prevents SSL stripping attacks where an attacker downgrades HTTPS to HTTP. Set with `Strict-Transport-Security` header.

## Secrets Management

**Q: How should secrets be managed in ASP.NET Core?**
> Development: User Secrets (`dotnet user-secrets`). Production: environment variables or cloud vaults (Azure Key Vault). Never: hardcode in code, commit to git, store in `appsettings.json` for production. Use `DefaultAzureCredential` for managed identity in Azure.

## Data Protection

**Q: What is the Data Protection API in ASP.NET Core?**
> A built-in encryption API for protecting sensitive data. Uses purpose strings for isolation (different purposes can't decrypt each other's data). Used internally for cookies, anti-forgery tokens, and session data. Can protect custom data with `Protect()`/`Unprotect()`.

## General

**Q: What are the OWASP Top 10?**
> Top web security risks: 1) Broken Access Control, 2) Cryptographic Failures, 3) Injection (SQL, XSS), 4) Insecure Design, 5) Security Misconfiguration, 6) Vulnerable Components, 7) Authentication Failures, 8) Data Integrity Failures, 9) Logging Failures, 10) SSRF. Every developer should know these.

**Q: What is the principle of least privilege?**
> Users and services should only have the minimum permissions needed. Database connections should use limited accounts. API endpoints should require specific authorization. Service accounts shouldn't have admin access. This limits the blast radius of a compromised account.
