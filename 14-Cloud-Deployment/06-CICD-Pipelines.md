# CI/CD Pipelines

## What Is CI/CD?

**CI (Continuous Integration)**: Automatically build and test code every time you push changes.
**CD (Continuous Deployment/Delivery)**: Automatically deploy tested code to staging or production.

```
Without CI/CD:
  Developer → Code → Manual build → Manual test → Manual deploy → Hope it works

With CI/CD:
  Developer → Push to Git → Auto build → Auto test → Auto deploy → Confidence
```

```
CI/CD Pipeline:

  Push to main
       ↓
  ┌─────────────────┐
  │  Build           │  dotnet build
  ├─────────────────┤
  │  Test            │  dotnet test
  ├─────────────────┤
  │  Publish         │  dotnet publish
  ├─────────────────┤
  │  Deploy          │  Push to Azure / Docker
  └─────────────────┘
       ↓
  Live in production
```

---

## GitHub Actions (Recommended)

### Basic Build and Test Pipeline

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '8.0.x'

      - name: Restore dependencies
        run: dotnet restore

      - name: Build
        run: dotnet build --no-restore --configuration Release

      - name: Run tests
        run: dotnet test --no-build --configuration Release --verbosity normal
```

### Full CI/CD Pipeline (Build → Test → Deploy)

```yaml
# .github/workflows/deploy.yml
name: CI/CD

on:
  push:
    branches: [main]

env:
  AZURE_WEBAPP_NAME: my-dotnet-api
  DOTNET_VERSION: '8.0.x'

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: ${{ env.DOTNET_VERSION }}

      - name: Restore
        run: dotnet restore

      - name: Build
        run: dotnet build --no-restore -c Release

      - name: Test
        run: dotnet test --no-build -c Release --verbosity normal

      - name: Publish
        run: dotnet publish -c Release -o ./publish --no-build

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: app
          path: ./publish

  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    environment: staging

    steps:
      - name: Download artifact
        uses: actions/download-artifact@v4
        with:
          name: app
          path: ./publish

      - name: Deploy to Azure (Staging)
        uses: azure/webapps-deploy@v3
        with:
          app-name: ${{ env.AZURE_WEBAPP_NAME }}
          slot-name: staging
          publish-profile: ${{ secrets.AZURE_PUBLISH_PROFILE_STAGING }}
          package: ./publish

  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production    # Requires manual approval

    steps:
      - name: Swap staging to production
        uses: azure/cli@v2
        with:
          inlineScript: |
            az webapp deployment slot swap \
              --resource-group MyApp-RG \
              --name ${{ env.AZURE_WEBAPP_NAME }} \
              --slot staging \
              --target-slot production
```

---

## Docker CI/CD Pipeline

```yaml
# .github/workflows/docker-deploy.yml
name: Docker CI/CD

on:
  push:
    branches: [main]

env:
  REGISTRY: myappregistry.azurecr.io
  IMAGE_NAME: my-dotnet-api

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Login to ACR
        uses: azure/docker-login@v2
        with:
          login-server: ${{ env.REGISTRY }}
          username: ${{ secrets.ACR_USERNAME }}
          password: ${{ secrets.ACR_PASSWORD }}

      - name: Build and push Docker image
        run: |
          docker build -t ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }} .
          docker build -t ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:latest .
          docker push ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
          docker push ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:latest

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to Azure App Service
        uses: azure/webapps-deploy@v3
        with:
          app-name: my-dotnet-api
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
```

---

## Azure DevOps Pipeline

```yaml
# azure-pipelines.yml
trigger:
  branches:
    include:
      - main

pool:
  vmImage: 'ubuntu-latest'

variables:
  buildConfiguration: 'Release'
  dotnetVersion: '8.0.x'

stages:
  - stage: Build
    jobs:
      - job: BuildAndTest
        steps:
          - task: UseDotNet@2
            inputs:
              version: $(dotnetVersion)

          - script: dotnet restore
            displayName: 'Restore'

          - script: dotnet build --no-restore -c $(buildConfiguration)
            displayName: 'Build'

          - script: dotnet test --no-build -c $(buildConfiguration)
            displayName: 'Test'

          - script: dotnet publish -c $(buildConfiguration) -o $(Build.ArtifactStagingDirectory)
            displayName: 'Publish'

          - task: PublishBuildArtifacts@1
            inputs:
              pathToPublish: $(Build.ArtifactStagingDirectory)
              artifactName: 'app'

  - stage: Deploy
    dependsOn: Build
    condition: succeeded()
    jobs:
      - deployment: DeployToAzure
        environment: 'production'
        strategy:
          runOnce:
            deploy:
              steps:
                - task: AzureWebApp@1
                  inputs:
                    azureSubscription: 'MyAzureConnection'
                    appName: 'my-dotnet-api'
                    package: '$(Pipeline.Workspace)/app'
```

---

## Database Migrations in CI/CD

```yaml
# Add migration step before deployment
- name: Apply Database Migrations
  run: |
    dotnet tool install --global dotnet-ef
    dotnet ef database update \
      --project src/MyApp.csproj \
      --connection "${{ secrets.DB_CONNECTION_STRING }}"
```

Or generate a SQL script for review:

```yaml
- name: Generate Migration Script
  run: |
    dotnet tool install --global dotnet-ef
    dotnet ef migrations script \
      --project src/MyApp.csproj \
      --idempotent \
      --output migrations.sql

- name: Upload Migration Script
  uses: actions/upload-artifact@v4
  with:
    name: migration-script
    path: migrations.sql
```

---

## Secrets Management

```
GitHub Actions:
  Settings → Secrets and variables → Actions → New repository secret

  AZURE_PUBLISH_PROFILE    → Download from Azure portal
  DB_CONNECTION_STRING     → Azure SQL connection string
  ACR_USERNAME             → Container registry username
  ACR_PASSWORD             → Container registry password
```

```yaml
# Access secrets in workflow
env:
  CONNECTION_STRING: ${{ secrets.DB_CONNECTION_STRING }}

steps:
  - name: Deploy
    run: echo "Deploying with secret (not printed)"
    env:
      MY_SECRET: ${{ secrets.SOME_SECRET }}
```

---

## Branch Strategy

```
main (production)
  ↑ merge (after PR review + CI passes)
develop
  ↑ merge
feature/add-products
  ↑ push
developer

Pipeline triggers:
  feature/* → CI only (build + test)
  develop   → CI + deploy to staging
  main      → CI + deploy to production
```

```yaml
on:
  push:
    branches: [main]          # Deploy to production
  pull_request:
    branches: [main, develop] # CI only (build + test)
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| CI                         | Auto build and test on every push                |
| CD                         | Auto deploy after successful CI                  |
| GitHub Actions             | CI/CD platform built into GitHub                 |
| Azure DevOps               | Microsoft's CI/CD platform                       |
| Workflow / Pipeline        | YAML file defining build steps                   |
| Artifacts                  | Published build output passed between jobs       |
| Environments               | Staging, production with approval gates          |
| Slot swap                  | Zero-downtime deployment via staging slots       |
| Secrets                    | Secure storage for credentials in CI/CD          |
| Branch strategy            | Feature → develop → main deployment flow         |
