# Cloud & Deployment — Interview Questions

## Azure

**Q: What is Azure App Service and what are deployment slots?**
> A fully managed platform for hosting web apps/APIs. Deployment slots are live environments (staging, production) that can be swapped instantly. Deploy to staging → test → swap to production = zero-downtime deployment. The swap is an instant DNS switch, not a redeployment.

**Q: How do you manage secrets in production?**
> Azure Key Vault for centralized secrets. Access via Managed Identity (no passwords in code). `AddAzureKeyVault()` integrates directly into ASP.NET Core configuration. Never store secrets in appsettings.json, environment variables are acceptable but Key Vault is preferred.

**Q: What is Managed Identity?**
> Azure-assigned identity for your app — no credentials to manage. Your App Service authenticates to Key Vault, SQL, Blob Storage without passwords. `DefaultAzureCredential()` auto-detects the identity. Eliminates secret rotation and credential leaks.

## Docker

**Q: What is a multi-stage Docker build?**
> First stage uses SDK image (large, has build tools) to compile and publish. Second stage uses runtime-only image (small, ~100MB). Final image only contains the compiled app — smaller, faster, more secure. `COPY --from=build` copies artifacts between stages.

**Q: What is the difference between `EXPOSE` and `ports` in Docker?**
> `EXPOSE` in Dockerfile is documentation — it declares which port the app listens on. `ports: ["5000:8080"]` in docker-compose actually maps host port 5000 to container port 8080. `EXPOSE` alone doesn't publish ports.

**Q: How do you handle database connections in Docker Compose?**
> Use service names as hostnames: `Server=db` (not localhost). Docker Compose creates a network where services resolve each other by name. Use `depends_on` for startup order (but it doesn't wait for readiness — use health checks or retry logic).

## CI/CD

**Q: What is the difference between CI and CD?**
> CI (Continuous Integration): automatically build and test on every commit. CD (Continuous Delivery): automatically deploy to staging after CI passes. CD (Continuous Deployment): automatically deploy to production. CI catches bugs early; CD reduces deployment friction.

**Q: How do you handle database migrations in CI/CD?**
> Options: 1) Run `dotnet ef database update` as a pipeline step before deployment. 2) Apply migrations on app startup (`db.Database.MigrateAsync()`). 3) Generate SQL scripts and run them separately. Option 1 is safest — migrations run independently of the app.

## Configuration

**Q: What is the ASP.NET Core configuration priority order?**
> From lowest to highest: `appsettings.json` → `appsettings.{Environment}.json` → User Secrets (dev only) → Environment Variables → Command-line args. Higher sources override lower ones. In Azure, App Settings are environment variables — they override appsettings.json.

**Q: What is the Options pattern and how do you validate it?**
> Strongly-typed configuration: bind a config section to a class with `Bind` or `Configure<T>`. Inject via `IOptions<T>`. Validate with `ValidateDataAnnotations()` and `ValidateOnStart()` — the app fails fast if configuration is invalid instead of crashing at runtime.

## Health Checks

**Q: What is the difference between liveness and readiness probes?**
> Liveness: "Is the app running?" — if it fails, the orchestrator restarts the container. Readiness: "Can it handle requests?" — if it fails, the load balancer stops routing traffic (but doesn't restart). Example: app is alive but database is down → not ready.

**Q: How do you implement custom health checks?**
> Implement `IHealthCheck` with a `CheckHealthAsync` method. Return `Healthy`, `Degraded`, or `Unhealthy`. Register with `AddCheck<MyHealthCheck>()`. Use tags to separate liveness and readiness checks. Custom checks can verify: disk space, queue depth, external APIs.

## General

**Q: What is the 12-Factor App methodology?**
> 12 principles for cloud-native apps: 1) Codebase in version control, 2) Explicit dependencies, 3) Config in environment variables, 4) Backing services as attached resources, 5) Separate build/release/run, 6) Stateless processes, 7) Port binding, 8) Concurrency via scaling, 9) Disposability, 10) Dev/prod parity, 11) Logs as event streams, 12) Admin processes.

**Q: How do you handle zero-downtime deployments?**
> Deployment slots (swap staging ↔ production). Rolling deployments (update instances one at a time). Blue-green deployment (two identical environments, switch traffic). Health checks ensure only healthy instances receive traffic during deployment.
