# Global Using Directives

## What Are Global Usings?

Normally, you add `using` statements at the top of **every file** that needs them. Global using directives (C# 10) let you declare a `using` **once** and have it apply to **every file** in the project.

```csharp
// Before: repeated in every single file
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;

// After: declare once, applies everywhere
global using System;
global using System.Collections.Generic;
global using System.Linq;
global using System.Threading.Tasks;
```

---

## How to Use Global Usings

### Option 1: In a Dedicated File (Recommended)

Create a file called `GlobalUsings.cs` (or `Usings.cs`) at the project root:

```csharp
// GlobalUsings.cs
global using System;
global using System.Collections.Generic;
global using System.Linq;
global using System.Threading.Tasks;
global using Microsoft.AspNetCore.Mvc;
global using Microsoft.EntityFrameworkCore;
global using MyApp.Models;
global using MyApp.DTOs;
global using MyApp.Services;
```

### Option 2: In `.csproj` File

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <Using Include="System.Collections.Generic" />
    <Using Include="Microsoft.AspNetCore.Mvc" />
    <Using Include="Microsoft.EntityFrameworkCore" />
    <Using Include="MyApp.Models" />
  </ItemGroup>
</Project>
```

### Option 3: In Any `.cs` File

Global usings can technically be in any file, but keeping them in one place is best practice:

```csharp
// Any .cs file - but don't scatter them
global using System.Text.Json;
```

---

## Implicit Usings (.NET 6+)

.NET 6+ projects have **implicit usings** enabled by default. The SDK automatically adds common namespaces based on your project type.

### Enable/Disable in `.csproj`

```xml
<PropertyGroup>
    <!-- Enabled by default in .NET 6+ -->
    <ImplicitUsings>enable</ImplicitUsings>
</PropertyGroup>
```

### What's Implicitly Included?

**Console App / Class Library (`Microsoft.NET.Sdk`):**
```csharp
global using System;
global using System.Collections.Generic;
global using System.IO;
global using System.Linq;
global using System.Net.Http;
global using System.Threading;
global using System.Threading.Tasks;
```

**ASP.NET Core (`Microsoft.NET.Sdk.Web`):**
```csharp
// Everything above, plus:
global using System.Net.Http.Json;
global using Microsoft.AspNetCore.Builder;
global using Microsoft.AspNetCore.Hosting;
global using Microsoft.AspNetCore.Http;
global using Microsoft.AspNetCore.Routing;
global using Microsoft.Extensions.Configuration;
global using Microsoft.Extensions.DependencyInjection;
global using Microsoft.Extensions.Hosting;
global using Microsoft.Extensions.Logging;
```

---

## Global Using Static

Import static members globally:

```csharp
// GlobalUsings.cs
global using static System.Console;
global using static System.Math;

// Now in any file:
WriteLine("Hello!");       // Instead of Console.WriteLine
var root = Sqrt(144);      // Instead of Math.Sqrt
var max = Max(10, 20);     // Instead of Math.Max
```

---

## Global Using Aliases

Create type aliases that work across the project:

```csharp
// GlobalUsings.cs
global using UserId = System.Int32;
global using Email = System.String;
global using OrderItems = System.Collections.Generic.List<MyApp.Models.OrderItem>;
global using JsonOptions = System.Text.Json.JsonSerializerOptions;

// Usage in any file
public class UserService
{
    public Task<User?> GetByIdAsync(UserId id) { ... }
    public Task<User?> GetByEmailAsync(Email email) { ... }
}
```

---

## Project Organization Pattern

A typical ASP.NET Core project setup:

```
MyApp/
├── GlobalUsings.cs          ← Global usings here
├── Program.cs
├── appsettings.json
├── Controllers/
├── Models/
├── DTOs/
├── Services/
└── Data/
```

```csharp
// GlobalUsings.cs - organized by category

// System
global using System.ComponentModel.DataAnnotations;
global using System.Text.Json;
global using System.Text.Json.Serialization;

// ASP.NET Core
global using Microsoft.AspNetCore.Mvc;
global using Microsoft.AspNetCore.Authorization;

// Entity Framework
global using Microsoft.EntityFrameworkCore;

// Project namespaces
global using MyApp.Data;
global using MyApp.Models;
global using MyApp.Models.Entities;
global using MyApp.DTOs;
global using MyApp.DTOs.Requests;
global using MyApp.DTOs.Responses;
global using MyApp.Services.Interfaces;
```

---

## Removing Implicit Usings

If an implicit using conflicts with your code:

```xml
<!-- In .csproj -->
<ItemGroup>
    <!-- Remove a specific implicit using -->
    <Using Remove="System.Net.Http" />
</ItemGroup>
```

---

## Best Practices

1. **Use a single `GlobalUsings.cs` file** - Keep all global usings in one place for discoverability
2. **Don't overdo it** - Only make namespaces global if they're used in most files
3. **Keep implicit usings enabled** - They reduce boilerplate for common types
4. **Organize by category** - Group system, framework, and project namespaces with comments
5. **Avoid global using static** in large projects - Can make it harder to find where a method comes from

### Good Candidates for Global Usings
- Framework namespaces used everywhere (`Microsoft.AspNetCore.Mvc`)
- Your own project namespaces (`MyApp.Models`, `MyApp.DTOs`)
- Common data annotations and validation

### Bad Candidates for Global Usings
- Namespaces used in only 1-2 files
- Namespaces with types that conflict across namespaces
- Third-party library namespaces used in specific layers only

---

## Summary

| Feature              | Syntax                                          | Scope        |
|----------------------|-------------------------------------------------|--------------|
| Regular using        | `using System.Linq;`                            | Single file  |
| Global using         | `global using System.Linq;`                     | Entire project |
| Global using static  | `global using static System.Math;`              | Entire project |
| Global using alias   | `global using Id = System.Int32;`               | Entire project |
| Implicit usings      | `<ImplicitUsings>enable</ImplicitUsings>`       | SDK-defined  |
| Remove implicit      | `<Using Remove="System.Net.Http" />`            | Per removal  |
