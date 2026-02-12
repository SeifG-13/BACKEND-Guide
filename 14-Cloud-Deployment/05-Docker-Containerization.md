# Docker Containerization

## What Is Docker?

Docker packages your application and all its dependencies into a **container** — a lightweight, standalone, portable unit that runs the same everywhere. No more "works on my machine" problems.

```
Without Docker:
  Dev machine:  .NET 8, SQL Server 2022, Windows 11        → Works
  Staging:      .NET 8, SQL Server 2019, Ubuntu 22.04      → Broken (wrong SQL version)
  Production:   .NET 7, SQL Server 2022, Ubuntu 20.04      → Broken (wrong .NET version)

With Docker:
  Dev machine:  Docker container (.NET 8, all dependencies) → Works
  Staging:      Same Docker container                        → Works
  Production:   Same Docker container                        → Works
```

---

## Key Concepts

| Concept       | Description                                           |
|--------------|-------------------------------------------------------|
| Image         | Blueprint/template for a container (read-only)       |
| Container     | Running instance of an image                         |
| Dockerfile    | Instructions to build an image                       |
| Registry      | Storage for images (Docker Hub, Azure Container Registry) |
| Volume        | Persistent storage for containers                    |
| Compose       | Define multi-container applications                  |

```
Dockerfile → (build) → Image → (run) → Container
                         ↕
                      Registry (store/share)
```

---

## Dockerfile for ASP.NET Core

```dockerfile
# Stage 1: Build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Copy csproj and restore (layer caching)
COPY *.csproj ./
RUN dotnet restore

# Copy everything else and build
COPY . ./
RUN dotnet publish -c Release -o /app/publish --no-restore

# Stage 2: Runtime (smaller image)
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime
WORKDIR /app

# Copy published output from build stage
COPY --from=build /app/publish .

# Expose port
EXPOSE 8080

# Set environment
ENV ASPNETCORE_URLS=http://+:8080
ENV ASPNETCORE_ENVIRONMENT=Production

# Start the app
ENTRYPOINT ["dotnet", "MyApp.dll"]
```

### Why Multi-Stage Build?

```
SDK image:     ~700 MB (includes compiler, tools)
Runtime image: ~200 MB (only what's needed to run)

Stage 1 (build):  Uses SDK to compile code
Stage 2 (runtime): Uses smaller runtime image with just the published output
→ Final image: ~200 MB instead of ~700 MB
```

---

## Building and Running

```bash
# Build the image
docker build -t my-dotnet-api .

# Run the container
docker run -d \
  --name my-api \
  -p 5000:8080 \
  -e "ConnectionStrings__DefaultConnection=Server=host.docker.internal;Database=MyApp;..." \
  -e "Jwt__Key=my-secret-key" \
  my-dotnet-api

# View logs
docker logs my-api

# Stop and remove
docker stop my-api
docker rm my-api
```

---

## .dockerignore

Exclude files from the build context:

```
# .dockerignore
bin/
obj/
.git/
.vs/
*.md
*.sln
docker-compose*.yml
.env
appsettings.Development.json
```

---

## Docker Compose (Multi-Container)

Run your API with SQL Server and Redis together:

```yaml
# docker-compose.yml
services:
  api:
    build: .
    ports:
      - "5000:8080"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ConnectionStrings__DefaultConnection=Server=sqlserver;Database=MyApp;User Id=sa;Password=YourStr0ng!Password;TrustServerCertificate=True;
      - Redis__ConnectionString=redis:6379
    depends_on:
      sqlserver:
        condition: service_healthy
      redis:
        condition: service_started

  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=YourStr0ng!Password
    ports:
      - "1433:1433"
    volumes:
      - sqldata:/var/opt/mssql
    healthcheck:
      test: /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P "YourStr0ng!Password" -C -Q "SELECT 1"
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:alpine
    ports:
      - "6379:6379"

volumes:
  sqldata:
```

```bash
# Start all services
docker compose up -d

# View logs
docker compose logs -f api

# Stop all services
docker compose down

# Stop and remove volumes (clean reset)
docker compose down -v
```

---

## Pushing to a Registry

### Docker Hub

```bash
docker login
docker tag my-dotnet-api username/my-dotnet-api:v1.0
docker push username/my-dotnet-api:v1.0
```

### Azure Container Registry (ACR)

```bash
# Create ACR
az acr create --name myappregistry --resource-group MyApp-RG --sku Basic

# Login
az acr login --name myappregistry

# Tag and push
docker tag my-dotnet-api myappregistry.azurecr.io/my-dotnet-api:v1.0
docker push myappregistry.azurecr.io/my-dotnet-api:v1.0

# Deploy to App Service from ACR
az webapp create \
  --name my-dotnet-api \
  --resource-group MyApp-RG \
  --plan MyApp-Plan \
  --deployment-container-image-name myappregistry.azurecr.io/my-dotnet-api:v1.0
```

---

## Health Check in Docker

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD curl -f http://localhost:8080/health || exit 1
```

```csharp
// Program.cs
builder.Services.AddHealthChecks();

app.MapHealthChecks("/health");
```

---

## Production Best Practices

```
✓ Use multi-stage builds (smaller images)
✓ Use .dockerignore to exclude unnecessary files
✓ Pin image versions (mcr.microsoft.com/dotnet/aspnet:8.0.1 not :latest)
✓ Run as non-root user
✓ Use environment variables for configuration (not appsettings)
✓ Add health checks
✓ Use Docker Compose for local development

✗ Don't store secrets in images (use env vars or Key Vault)
✗ Don't use :latest tag in production
✗ Don't run as root
```

### Run as Non-Root User

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime
WORKDIR /app

# Create non-root user
RUN adduser --disabled-password --gecos '' appuser

COPY --from=build /app/publish .

# Switch to non-root user
USER appuser

EXPOSE 8080
ENTRYPOINT ["dotnet", "MyApp.dll"]
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Docker                     | Containerize apps with all dependencies          |
| Dockerfile                 | Build instructions for creating an image         |
| Multi-stage build          | Separate build and runtime (smaller image)       |
| Docker Compose             | Define multi-container apps (API + DB + Redis)   |
| Registry                   | Store and share images (Docker Hub, ACR)         |
| Volume                     | Persistent storage across container restarts     |
| Health check               | Monitor container health                         |
| Non-root user              | Security best practice                           |
| `docker compose up -d`     | Start all services in background                 |
