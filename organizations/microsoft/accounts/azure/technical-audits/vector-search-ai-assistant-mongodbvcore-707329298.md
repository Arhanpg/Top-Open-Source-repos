# Azure/Vector-Search-AI-Assistant-MongoDBvCore

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Vector-Search-AI-Assistant-MongoDBvCore
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T21:07:19+00:00

## Project purpose

This solution demonstrates how to design and implement a **RAG Pattern** solution that incorporates Azure Cosmos DB for MongoDB vCore vector database capabilities with Azure OpenAI Service to build a vector search solution with an AI assistant user interface. The solution shows how to generate vectors on data stored in Azure Cosmos DB for MongoDB vCore using Azure OpenAI Service, then shows how to generate vectors from natural language user input which is then used in to perform a vector search using Azure Cosmos DB for MongoDB vCore. The vector query response payload is then passed to Azure OpenAI Service which generates responses back to the user. This solution includes additional key concepts such as managing conversational context and history, managing tokens consumed by Azure OpenAI Service, as well as understanding how to write prompts for large language models so they produce the 

## Why this project is used

Microsoft Official Build & Modernize AI Apps reference solution and content for implementing RAG Pattern solutions using vector search with Azure Cosmos DB MongoDB vCore with an AI assistant user experience.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, HTML, Bicep, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Search/Constants/Interface.cs, Search/Constants/Participants.cs, Search/Options/Chat.cs, Search/Pages/Error.cshtml.cs

## Setup and usage

- Easy Installation: All connection information for Azure Cosmos DB and Azure OpenAI Service is zero-touch and injected as environment variables into Azure App Service and Azure Functions at deployment time.
- Easy Installation: **Note:** You must have access to Azure OpenAI Service from your subscription before attempting to deploy this application.
- Easy Installation: [](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FVector-Search-Ai-Assistant-MongoDBvCore%2Fmain%2Fazuredeploy.json)
- Easy Installation: The provided ARM or Bicep Template will provision the following resources:
- Easy Installation: 1. Azure Cosmos DB for MongoDB vCore. This stores retail data with IVF or HNSW vectors and the user prompts and completions from the chat application.
- Easy Installation: 1. Azure App service. This will be configured to deploy the Search web application from **this** GitHub repository. This will work fine if no changes are made. If you want it to deploy from your forked repository, modify the Deploy To Azure button below.
- Easy Installation: 1. Azure Open AI account with the gpt-35-turbo and text-embedding-ada-002 models deployed.
- Easy Installation: 1. Azure Functions. This will run on the same hosting plan as the Azure App Service.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/Vector-Search-AI-Assistant-MongoDBvCore/blob/main/README.md
- README SHA: 04febe29483dd4958016eb742ccfd2e7d7a820a7
- Manifests: none
- Sampled source files: Search/Constants/Interface.cs, Search/Constants/Participants.cs, Search/Options/Chat.cs, Search/Pages/Error.cshtml.cs
- Git tree state: captured
- Evidence fingerprint: 154ed76444110ce05dd3b97707a6bce3c7dee96bc925c62ac3a250225947e0c4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
