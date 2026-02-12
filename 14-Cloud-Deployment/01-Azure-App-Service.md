# Azure App Service

## What Is Azure App Service?

Azure App Service is a **fully managed platform** for hosting web applications, APIs, and backends. You deploy your code and Azure handles the infrastructure — servers, OS patching, scaling, load balancing, and SSL.

```
Traditional Hosting:
  You manage: Server hardware → OS → Runtime → Networking → SSL → Scaling → Your App

Azure App Service:
  Azure manages: Server → OS → Runtime → Networking → SSL → Scaling
  You manage: Your App
```

---

## App Service Plans

The plan determines the resources (CPU, RAM) and features available:

| Tier         | Use Case                    | Features                                    |
|-------------|-----------------------------|--------------------------------------------|
| Free (F1)    | Testing                    | 1 GB disk, shared CPU, no custom domain    |
| Basic (B1)   | Dev/test                   | Custom domain, SSL, manual scale           |
| Standard (S1)| Production                 | Auto-scale, slots, daily backups           |
| Premium (P1) | High-performance           | More CPU/RAM, VNET, more slots             |

---

## Deploying a .NET API

### Method 1: Visual Studio Publish

```
1. Right-click project → Publish
2. Select Azure → Azure App Service
3. Choose subscription and resource group
4. Click Create/Publish
```

### Method 2: Azure CLI

```bash
# Login
az login

# Create resource group
az group create --name MyApp-RG --location eastus

# Create App Service plan
az appservice plan create \
  --name MyApp-Plan \
  --resource-group MyApp-RG \
  --sku B1 \
  --is-linux

# Create web app
az webapp create \
  --name my-dotnet-api \
  --resource-group MyApp-RG \
  --plan MyApp-Plan \
  --runtime "DOTNET|8.0"

# Deploy from local
dotnet publish -c Release -o ./publish
cd publish
zip -r ../deploy.zip .
az webapp deployment source config-zip \
  --resource-group MyApp-RG \
  --name my-dotnet-api \
  --src ../deploy.zip
```

### Method 3: GitHub Actions (Recommended)

```yaml
# .github/workflows/deploy.yml
name: Deploy to Azure

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '8.0.x'

      - name: Publish
        run: dotnet publish -c Release -o ./publish

      - name: Deploy to Azure
        uses: azure/webapps-deploy@v3
        with:
          app-name: my-dotnet-api
          publish-profile: ${{ secrets.AZURE_PUBLISH_PROFILE }}
          package: ./publish
```

---

## Configuration

### App Settings (Environment Variables)

```bash
# Set app settings via CLI
az webapp config appsettings set \
  --resource-group MyApp-RG \
  --name my-dotnet-api \
  --settings \
    "ConnectionStrings__DefaultConnection=Server=tcp:mydb.database.windows.net;..." \
    "Jwt__Key=my-super-secret-key" \
    "Jwt__Issuer=my-dotnet-api"
```

These override `appsettings.json` values at runtime:

```csharp
// In your app, these are accessed normally:
var connectionString = builder.Configuration.GetConnectionString("DefaultConnection");
var jwtKey = builder.Configuration["Jwt:Key"];
// Azure App Settings use __ (double underscore) for nested keys
// "Jwt__Key" maps to "Jwt:Key" in configuration
```

### Connection Strings

```bash
az webapp config connection-string set \
  --resource-group MyApp-RG \
  --name my-dotnet-api \
  --connection-string-type SQLAzure \
  --settings DefaultConnection="Server=tcp:mydb.database.windows.net,1433;..."
```

---

## Deployment Slots (Zero-Downtime Deploys)

Slots let you deploy to a staging environment, verify, then swap to production:

```bash
# Create a staging slot
az webapp deployment slot create \
  --name my-dotnet-api \
  --resource-group MyApp-RG \
  --slot staging

# Deploy to staging
az webapp deployment source config-zip \
  --resource-group MyApp-RG \
  --name my-dotnet-api \
  --slot staging \
  --src deploy.zip

# Test staging: https://my-dotnet-api-staging.azurewebsites.net

# Swap staging → production (zero downtime)
az webapp deployment slot swap \
  --resource-group MyApp-RG \
  --name my-dotnet-api \
  --slot staging \
  --target-slot production
```

```
Before swap:
  Production: v1.0 (live traffic)
  Staging:    v2.0 (testing)

After swap:
  Production: v2.0 (live traffic — instant, no downtime)
  Staging:    v1.0 (rollback available)
```

---

## Scaling

### Vertical Scaling (Scale Up)

Change to a bigger plan:

```bash
az appservice plan update \
  --name MyApp-Plan \
  --resource-group MyApp-RG \
  --sku S2   # More CPU and RAM
```

### Horizontal Scaling (Scale Out)

Run multiple instances behind a load balancer:

```bash
# Manual scale
az webapp scale \
  --name my-dotnet-api \
  --resource-group MyApp-RG \
  --instance-count 3

# Auto-scale based on CPU
az monitor autoscale create \
  --resource-group MyApp-RG \
  --resource my-dotnet-api \
  --resource-type Microsoft.Web/serverFarms \
  --min-count 1 \
  --max-count 10 \
  --count 2
```

---

## Logging and Diagnostics

```bash
# Enable application logging
az webapp log config \
  --name my-dotnet-api \
  --resource-group MyApp-RG \
  --application-logging filesystem \
  --level information

# Stream live logs
az webapp log tail \
  --name my-dotnet-api \
  --resource-group MyApp-RG
```

```csharp
// Your app's ILogger output goes to App Service logs automatically
app.MapGet("/api/health", (ILogger<Program> logger) =>
{
    logger.LogInformation("Health check hit at {Time}", DateTime.UtcNow);
    return Results.Ok("Healthy");
});
```

---

## Custom Domain and SSL

```bash
# Add custom domain
az webapp config hostname add \
  --webapp-name my-dotnet-api \
  --resource-group MyApp-RG \
  --hostname api.myapp.com

# Add managed SSL certificate (free)
az webapp config ssl bind \
  --name my-dotnet-api \
  --resource-group MyApp-RG \
  --certificate-thumbprint <thumbprint> \
  --ssl-type SNI
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| App Service                | Managed platform for hosting web apps/APIs       |
| App Service Plan           | Resource tier (CPU, RAM, features)               |
| Deployment slots           | Staging environment for zero-downtime deploys    |
| App Settings               | Environment variables (override appsettings.json)|
| Scale up                   | Bigger machine (vertical)                        |
| Scale out                  | More instances (horizontal)                      |
| GitHub Actions             | CI/CD pipeline for automated deploys             |
| Managed SSL                | Free HTTPS certificates                          |
| Log streaming              | Live application logs via CLI                    |
