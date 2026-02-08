# Azure Portfolio Web API (Bicep + Azure DevOps)

A production‑style Node.js Web API deployed to Azure App Service with Bicep infrastructure‑as‑code and an Azure DevOps CI/CD pipeline. This repo is designed to look great to hiring managers: clean structure, strong defaults, staging slot deploys, and observable infrastructure.

## What’s Included
- Node.js Web API (`/healthz`, `/api/time`, `/api/echo`, `/api/config`)
- Bicep infrastructure for:
  - App Service (Linux) with Managed Identity
  - App Service Plan (P1v3 by default)
  - Application Insights + Log Analytics
  - Key Vault with secret reference
  - Storage Account
  - Diagnostic settings wired to Log Analytics
  - Optional staging slot for blue/green swaps
- Azure DevOps pipeline with build, infra deploy, slot deploy, and swap

## Repository Layout
- `src/server.js` API app
- `test/health.test.js` sample test
- `infra/main.bicep` infrastructure definition
- `infra/parameters.dev.json` dev parameters
- `infra/parameters.prod.json` prod parameters
- `pipelines/azure-pipelines.yml` Azure DevOps pipeline

## Prerequisites
- Azure subscription with permission to create resources
- Azure DevOps organization and a project
- Azure CLI installed
- Node.js 18+

## Local Development
```bash
npm install
npm test
npm run dev
```
Then hit `http://localhost:3000/healthz`.

## Azure Naming Notes
- `appName` is used in the App Service name and must be globally unique.
- Resource names are lowercased by Bicep.

## Azure Deployment (Manual)
1. Login to Azure.
```bash
az login
```
2. Create a resource group.
```bash
az group create -n rg-portfolio-api-dev -l eastus
```
3. Deploy infrastructure.
```bash
az deployment group create \
  -g rg-portfolio-api-dev \
  -f infra/main.bicep \
  -p environment=dev appName=portfolio-api location=eastus enableStagingSlot=true
```

## Azure DevOps Setup
1. Create an Azure DevOps project.
2. Create a service connection.
3. Give the service connection `Contributor` on the subscription or resource group.
4. Create a new pipeline that uses `pipelines/azure-pipelines.yml`.

## Create the Azure DevOps Service Connection
1. In Azure DevOps, go to `Project settings` → `Service connections`.
2. Select `New service connection`.
3. Choose `Azure Resource Manager`.
4. Pick `Service principal (automatic)` for a simple setup.
5. Select your subscription and resource group.
6. Name it. Example: `AZURE_SERVICE_CONNECTION`.

## Configure the Pipeline Variables
Open `pipelines/azure-pipelines.yml` and update:
- `azureSubscription` to your service connection name
- `appName` to a globally unique name
- `resourceGroupName` to your RG name
- `location` to your Azure region
- `environment` to `dev` or `prod`

## Pipeline Stages
1. Build & Test
2. Deploy Infrastructure (Bicep)
3. Deploy App to a staging slot
4. Swap staging to production

## App Configuration
App settings are set in Bicep:
- `WEBSITE_RUN_FROM_PACKAGE=1`
- `APPINSIGHTS_CONNECTION_STRING` and `APPLICATIONINSIGHTS_CONNECTION_STRING`
- `LOG_LEVEL`
- `REGION_NAME`
- `SAMPLE_API_KEY` via Key Vault reference

## Post‑Deploy Verification
1. In the Azure portal, open the App Service.
2. Browse to `https://<appName>-<environment>.azurewebsites.net/healthz`.
3. Verify logs in Application Insights.
4. Confirm Key Vault secret access by hitting `/api/config` and checking `hasSampleSecret` is true.

## Cost Notes
- App Service Plan P1v3 is a paid tier.
- Log Analytics has ingestion costs.
- Key Vault and Storage are low‑cost but not free.

## Cleanup
To remove everything:
```bash
az group delete -n rg-portfolio-api-dev
```

## API Endpoints
- `GET /healthz`
- `GET /api/time`
- `POST /api/echo`
- `GET /api/config`

## Customization Ideas
- Add OpenAPI/Swagger docs
- Add Redis and background jobs
- Add VNet integration + Private Endpoints
- Add canary rollout rules for slots

---
