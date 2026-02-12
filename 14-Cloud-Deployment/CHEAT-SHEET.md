# Cloud & Deployment — Quick Revision Cheat Sheet

## Azure App Service
```bash
# Deploy via CLI
az webapp create --name myapi --resource-group mygroup --plan myplan --runtime "DOTNET|8.0"
az webapp deploy --name myapi --src-path ./publish.zip --type zip

# App Settings (environment variables)
az webapp config appsettings set --name myapi --settings "ConnectionStrings__Default=Server=..."
```
```
Tiers:  Free/Shared (dev) → Basic (small prod) → Standard (scaling) → Premium (high perf)
Slots:  Staging slot → test → swap to Production (zero downtime)
Scale:  Manual (set instance count) or Auto (CPU > 70% → add instances)
```

## Azure SQL Database
```csharp
builder.Services.AddDbContext<AppDbContext>(o =>
    o.UseSqlServer(connStr, sql => sql.EnableRetryOnFailure(3)));
// Use Managed Identity in production (no password in connection string)
```

## Azure Blob Storage
```csharp
var client = new BlobServiceClient(connectionString);
var container = client.GetBlobContainerClient("uploads");
await container.UploadBlobAsync(fileName, stream);                // Upload
var blob = container.GetBlobClient(fileName);
var download = await blob.DownloadContentAsync();                  // Download
await blob.DeleteAsync();                                          // Delete

// SAS Token (temporary access URL)
var sasUri = blob.GenerateSasUri(BlobSasPermissions.Read, DateTimeOffset.UtcNow.AddHours(1));
```

## Azure Key Vault
```csharp
builder.Configuration.AddAzureKeyVault(
    new Uri("https://myvault.vault.azure.net/"),
    new DefaultAzureCredential());
// Secrets accessed as configuration: builder.Configuration["Jwt:Key"]
// Use Managed Identity — no credentials in code
```

## Docker
```dockerfile
# Multi-stage Dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY *.csproj .
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release -o /app

FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build /app .
USER app
EXPOSE 8080
ENTRYPOINT ["dotnet", "MyApi.dll"]
```
```yaml
# docker-compose.yml
services:
  api:
    build: .
    ports: ["5000:8080"]
    environment:
      - ConnectionStrings__Default=Server=db;Database=MyDb;User=sa;Password=Pass123!
    depends_on: [db, redis]
  db:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      SA_PASSWORD: "Pass123!"
      ACCEPT_EULA: "Y"
    ports: ["1433:1433"]
  redis:
    image: redis:alpine
    ports: ["6379:6379"]
```

## CI/CD (GitHub Actions)
```yaml
name: CI/CD
on: push
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with: { dotnet-version: '8.0.x' }
      - run: dotnet restore
      - run: dotnet build --no-restore
      - run: dotnet test --no-build
      - run: dotnet publish -c Release -o ./publish
      - uses: azure/webapps-deploy@v3
        with:
          app-name: myapi
          publish-profile: ${{ secrets.AZURE_PUBLISH_PROFILE }}
          package: ./publish
```

## Environment Configuration
```csharp
// Priority (highest wins):
// Command-line args > Env vars > User Secrets > appsettings.{Env}.json > appsettings.json

// Options pattern with validation
builder.Services.AddOptions<JwtSettings>()
    .BindConfiguration("Jwt")
    .ValidateDataAnnotations()
    .ValidateOnStart();
```

## Health Checks
```csharp
builder.Services.AddHealthChecks()
    .AddSqlServer(connStr, name: "database")
    .AddRedis("localhost:6379", name: "redis")
    .AddUrlGroup(new Uri("https://api.external.com"), name: "external-api");

app.MapHealthChecks("/health");
app.MapHealthChecks("/health/ready", new() { Predicate = check => check.Tags.Contains("ready") });
```
```
Liveness:  /health/live   → "Is the app running?" (restart if not)
Readiness: /health/ready  → "Can it handle requests?" (remove from LB if not)
```
