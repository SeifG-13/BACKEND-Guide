# Authentication & Authorization — Interview Questions

## Fundamentals

**Q: What is the difference between Authentication and Authorization?**
> Authentication verifies identity (WHO are you? — login, JWT, cookies). Authorization determines access (WHAT can you do? — roles, policies). Authentication always comes first. In ASP.NET Core: `UseAuthentication()` before `UseAuthorization()`.

**Q: What is a JWT and what are its parts?**
> JWT (JSON Web Token) has three base64-encoded parts separated by dots: **Header** (algorithm, type), **Payload** (claims — user ID, roles, expiration), **Signature** (verifies the token hasn't been tampered with). The server validates the signature using a secret key. JWTs are stateless — the server doesn't store session state.

**Q: How do you secure a JWT?**
> Use HTTPS (prevent interception). Short expiration (15-60 min). Use HttpOnly cookies or secure storage (not localStorage). Validate issuer, audience, and expiration. Use strong signing keys (256+ bits). Implement refresh token rotation. Never put sensitive data in the payload (it's base64, not encrypted).

## Refresh Tokens

**Q: Why do we need refresh tokens?**
> Access tokens are short-lived for security (if stolen, limited damage). Refresh tokens are long-lived and stored in the database. When the access token expires, the client uses the refresh token to get a new pair. This avoids forcing the user to re-login while maintaining security.

**Q: What is refresh token rotation?**
> Each time a refresh token is used, it's invalidated and a new one is issued. If an attacker steals and uses a refresh token that was already used, the system detects the reuse, invalidates all tokens for that user, and forces re-authentication.

## ASP.NET Core Identity

**Q: What does ASP.NET Core Identity provide?**
> User management (register, login), password hashing (PBKDF2), role management, claims management, email confirmation, two-factor authentication, account lockout, external login providers. It uses EF Core for storage.

## Authorization

**Q: What is the difference between Role-Based and Policy-Based authorization?**
> Role-Based: simple — `[Authorize(Roles = "Admin")]` checks if user has the role. Policy-Based: flexible — policies can combine requirements (roles + claims + custom logic). Policies are the recommended approach in ASP.NET Core because they're more expressive and testable.

**Q: How do you create a custom authorization requirement?**
> Create a class implementing `IAuthorizationRequirement`. Create a handler inheriting `AuthorizationHandler<TRequirement>`. Override `HandleRequirementAsync` — call `context.Succeed(requirement)` if authorized. Register the handler in DI. Use in a policy: `AddPolicy("name", p => p.AddRequirements(new MyRequirement()))`.

**Q: What is Claims-Based authorization?**
> Claims are key-value pairs describing the user (name, email, permissions). Claims-based auth checks for specific claims: `policy.RequireClaim("Department", "Engineering")`. More flexible than roles — claims can represent any user attribute.

## OAuth 2.0 / OpenID Connect

**Q: What is the difference between OAuth 2.0 and OpenID Connect?**
> OAuth 2.0 is for **authorization** — granting access to resources (access tokens). OpenID Connect is built on OAuth 2.0 and adds **authentication** — verifying identity (ID tokens). OAuth = "can this app access my photos?". OIDC = "who is this user?".

**Q: Explain the Authorization Code Flow.**
> 1) App redirects to auth server. 2) User logs in and consents. 3) Auth server redirects back with an authorization code. 4) App exchanges code for tokens (server-to-server, secure). 5) App receives access + ID tokens. The code exchange happens server-side, so tokens are never exposed to the browser.

**Q: What is PKCE and why is it important?**
> Proof Key for Code Exchange. The client generates a random `code_verifier`, sends its hash (`code_challenge`) in the auth request, then sends the original `code_verifier` when exchanging the code. This prevents authorization code interception attacks, especially in mobile/SPA apps.

## Cookie vs JWT

**Q: When would you use cookies vs JWT for authentication?**
> Cookies: server-rendered apps (MVC/Razor), same-domain, automatic sending, built-in CSRF protection. JWT: SPAs, mobile apps, cross-domain APIs, microservices, stateless servers. Cookies are simpler for web apps; JWTs are more flexible for distributed systems.
