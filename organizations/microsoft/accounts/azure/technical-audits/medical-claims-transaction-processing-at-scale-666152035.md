# Azure/Medical-Claims-Transaction-Processing-at-scale

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Medical-Claims-Transaction-Processing-at-scale
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:19:44+00:00

## Project purpose

This repository provides a code sample in .NET on how you might use a combination of Azure Functions, Azure Cosmos DB, Azure OpenAI Service and Azure Event Hubs to implement an event-driven medical insurance claims process. With minimal changes this could be modified to work for other insurance processes.

## Why this project is used

This repository provides a code sample in .NET on how you might use a combination of Azure Functions, Azure Cosmos DB, Azure OpenAI Service and Azure Event Hubs to implement an event-driven medical insurance claims process. With minimal changes this could be modified to work for other insurance processes.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: CSS, C#, JavaScript, PowerShell, Bicep, Mustache, Shell, SCSS, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @heroicons/react, @material-tailwind/react, autoprefixer, axios, flowbite, flowbite-react, moment, next, postcss, react, react-dom, react-icons, sass, swr, tailwindcss
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/CoreClaims.Infrastructure/BusinessRules/BusinessRulesOptions.cs, src/CoreClaims.Infrastructure/BusinessRules/CoreBusinessRule.cs, src/CoreClaims.Infrastructure/BusinessRules/ICoreBusinessRule.cs, src/CoreClaims.Infrastructure/Constants.cs

## Setup and usage

- Quickstart: 1. After deployment is complete, go to the resource group for your deployment and open the Azure Storage Account prefixed with web. This is the storage account hosting the static web app.
- Quickstart: 1. Select the Static website blade in the left-hand navigation pane and copy the site URL from the Primary endpoint field in the detail view.
- Quickstart: 1. Browse to the URL copied in the previous step to access the web app.
- Quickstart: > - Azure Cosmos DB account (1 database with 1000 RUs autoscale shared with 4 collections, and 3 containers with dedicated RUs) with Analytical Store enabled
- Quickstart: > - Azure Event Hubs standard
- Quickstart: > - Azure Kubernetes Service (AKS) or Azure Container Apps (ACA)
- Quickstart: > - Azure Application Insights
- Quickstart: > - Azure OpenAI Service

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/Medical-Claims-Transaction-Processing-at-scale/blob/main/README.md
- README SHA: 158d6985eba6dfb021b7ed26330e2c05ce32fc4a
- Manifests: src/CoreClaims.WebAPI/Dockerfile, src/CoreClaims.WorkerService/Dockerfile, ui/medical-claims-ui/package.json
- Sampled source files: src/CoreClaims.Infrastructure/BusinessRules/BusinessRulesOptions.cs, src/CoreClaims.Infrastructure/BusinessRules/CoreBusinessRule.cs, src/CoreClaims.Infrastructure/BusinessRules/ICoreBusinessRule.cs, src/CoreClaims.Infrastructure/Constants.cs
- Git tree state: captured
- Evidence fingerprint: 0f49b8078dd61725eb73f96f33d5301dae1e32edb1a20d1f90fa040fc9b693ec

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
