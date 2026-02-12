# Azure SQL Database

## What Is Azure SQL Database?

Azure SQL Database is a **fully managed relational database** in the cloud. It's SQL Server without the infrastructure — Azure handles backups, patching, high availability, and scaling.

```
On-Premises SQL Server:
  You manage: Hardware → OS → SQL Server → Backups → HA → Patching → Security

Azure SQL Database:
  Azure manages: Hardware → OS → SQL Server → Backups → HA → Patching
  You manage: Database schema, queries, and connection strings
```

---

## Creating an Azure SQL Database

### Azure CLI

```bash
# Create SQL Server (logical server)
az sql server create \
  --name my-sql-server \
  --resource-group MyApp-RG \
  --location eastus \
  --admin-user sqladmin \
  --admin-password "YourStr0ng!Password"

# Create database
az sql db create \
  --resource-group MyApp-RG \
  --server my-sql-server \
  --name MyAppDb \
  --service-objective S0     # Basic tier

# Allow Azure services to connect
az sql server firewall-rule create \
  --resource-group MyApp-RG \
  --server my-sql-server \
  --name AllowAzureServices \
  --start-ip-address 0.0.0.0 \
  --end-ip-address 0.0.0.0

# Allow your IP (for local development)
az sql server firewall-rule create \
  --resource-group MyApp-RG \
  --server my-sql-server \
  --name AllowMyIP \
  --start-ip-address YOUR_IP \
  --end-ip-address YOUR_IP
```

---

## Connection String

```
Server=tcp:my-sql-server.database.windows.net,1433;
Database=MyAppDb;
User ID=sqladmin;
Password=YourStr0ng!Password;
Encrypt=True;
TrustServerCertificate=False;
Connection Timeout=30;
```

### In appsettings.json (Development)

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=tcp:my-sql-server.database.windows.net,1433;Database=MyAppDb;User ID=sqladmin;Password=YourStr0ng!Password;Encrypt=True;TrustServerCertificate=False;"
  }
}
```

### In Azure App Service (Production)

Set as a connection string in App Settings — never commit credentials to code:

```bash
az webapp config connection-string set \
  --resource-group MyApp-RG \
  --name my-dotnet-api \
  --connection-string-type SQLAzure \
  --settings DefaultConnection="Server=tcp:my-sql-server.database.windows.net,1433;Database=MyAppDb;User ID=sqladmin;Password=YourStr0ng!Password;Encrypt=True;"
```

---

## EF Core Configuration

```csharp
// Program.cs
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection"),
        sqlOptions =>
        {
            // Retry on transient failures (network blips, Azure maintenance)
            sqlOptions.EnableRetryOnFailure(
                maxRetryCount: 5,
                maxRetryDelay: TimeSpan.FromSeconds(30),
                errorNumbersToAdd: null);

            // Command timeout
            sqlOptions.CommandTimeout(30);
        }));
```

---

## Running Migrations on Azure

### Option 1: From Local Machine

```bash
# Point to Azure SQL connection string
dotnet ef database update \
  --connection "Server=tcp:my-sql-server.database.windows.net,1433;Database=MyAppDb;..."
```

### Option 2: On Startup (Automatic)

```csharp
// Program.cs — apply migrations on startup
using (var scope = app.Services.CreateScope())
{
    var context = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    await context.Database.MigrateAsync();
}
```

### Option 3: In CI/CD Pipeline

```yaml
# In GitHub Actions
- name: Apply Migrations
  run: |
    dotnet tool install --global dotnet-ef
    dotnet ef database update \
      --project src/MyApp.csproj \
      --connection "${{ secrets.AZURE_SQL_CONNECTION }}"
```

---

## Managed Identity (Passwordless Auth)

Instead of storing passwords, use Azure Managed Identity:

```bash
# Enable managed identity on App Service
az webapp identity assign \
  --name my-dotnet-api \
  --resource-group MyApp-RG

# Grant the identity access to the SQL database
az sql server ad-admin create \
  --resource-group MyApp-RG \
  --server my-sql-server \
  --display-name "App Service Identity" \
  --object-id <managed-identity-object-id>
```

```csharp
// Connection string without password
"Server=tcp:my-sql-server.database.windows.net,1433;Database=MyAppDb;Authentication=Active Directory Default;"
```

```csharp
// Program.cs with Azure Identity
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection")));

// The "Active Directory Default" authentication mode uses Managed Identity automatically
```

---

## Service Tiers

| Tier               | DTUs/vCores  | Storage   | Best For                         |
|-------------------|-------------|-----------|----------------------------------|
| Basic              | 5 DTU       | 2 GB      | Light workloads, dev/test        |
| Standard (S0-S12)  | 10-3000 DTU | 250 GB    | Most production workloads        |
| Premium (P1-P15)   | 125-4000 DTU| 1 TB      | High I/O, in-memory OLTP        |
| Serverless          | Auto-scale  | Auto      | Intermittent usage, cost savings |
| Hyperscale          | Up to 100 vCores | 100 TB | Very large databases          |

### Serverless (Pay Per Use)

```bash
az sql db create \
  --resource-group MyApp-RG \
  --server my-sql-server \
  --name MyAppDb \
  --edition GeneralPurpose \
  --compute-model Serverless \
  --auto-pause-delay 60 \        # Pause after 60 min of inactivity
  --min-capacity 0.5 \           # Minimum vCores
  --max-capacity 2               # Maximum vCores
```

---

## Backups and Restore

Azure SQL automatically takes backups:

```
Backup frequency:
  Full backup:          Weekly
  Differential backup:  Every 12-24 hours
  Transaction log:      Every 5-10 minutes

Retention:
  Basic: 7 days
  Standard/Premium: 35 days
  Long-term: Up to 10 years
```

```bash
# Restore to a point in time
az sql db restore \
  --resource-group MyApp-RG \
  --server my-sql-server \
  --name MyAppDb-Restored \
  --dest-name MyAppDb-Restored \
  --time "2024-06-15T10:00:00Z"
```

---

## Monitoring

```bash
# Check database performance metrics
az sql db show \
  --resource-group MyApp-RG \
  --server my-sql-server \
  --name MyAppDb

# Enable auditing
az sql db audit-policy update \
  --resource-group MyApp-RG \
  --server my-sql-server \
  --name MyAppDb \
  --state Enabled \
  --storage-account mystorageaccount
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Azure SQL Database         | Fully managed SQL Server in the cloud            |
| Logical server             | Container for databases (not a VM)               |
| Connection string          | Use Encrypt=True for Azure                       |
| EnableRetryOnFailure       | Handle transient Azure failures                  |
| Firewall rules             | Whitelist IPs that can connect                   |
| Managed Identity           | Passwordless authentication                      |
| Serverless tier            | Auto-scale, auto-pause, pay per use              |
| Automatic backups          | Point-in-time restore up to 35 days              |
| Migrations                 | Run from CLI, CI/CD, or on app startup           |
