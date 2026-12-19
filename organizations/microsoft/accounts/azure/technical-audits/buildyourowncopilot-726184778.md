# Azure/BuildYourOwnCopilot

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/BuildYourOwnCopilot
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T19:01:28+00:00

## Project purpose

This solution demonstrates how to design and implement a Generative AI solution that incorporates Azure Cosmos DB with Azure OpenAI Service along with other key Azure services, to build an AI assistant user interface. The core Large Language Model (LLM) interaction pattern is Retrieval Augmented Generation (RAG) and the LLM orchestrator used to implement the pattern is Semantic Kernel.

## Why this project is used

Reference solution for how to build your own production-ready Copilot in Azure on .NET 8 using: Azure Cosmos DB and its vector database capabilities, containerized and running on AKS or ACA using Managed Identities and Semantic Kernel Agents and Plug-ins for Azure OpenAI Service.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, Bicep, PowerShell, HTML, Dockerfile, Mustache, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/ChatAPI/ChatEndpoints.cs, src/ChatAPI/Program.cs, src/Common/Exceptions/ItemTransformerException.cs, src/Common/Extensions/JsonExtensions.cs

## Setup and usage

- Getting Started: To deploy the solution follow the Deployment steps below. Once deployed, follow these links to get familiar with and explore the solution.
- Getting Started: - Key Concepts to Understand
- Getting Started: - Solution QuickStart
- Getting Started: - Run and Debug Locally

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/BuildYourOwnCopilot/blob/main/README.md
- README SHA: eb4efb608ef987370eb61d504c93c36621b59ea4
- Manifests: src/ChatAPI/Dockerfile, src/UserPortal/Dockerfile, infra/aks/.devcontainer/Dockerfile
- Sampled source files: src/ChatAPI/ChatEndpoints.cs, src/ChatAPI/Program.cs, src/Common/Exceptions/ItemTransformerException.cs, src/Common/Extensions/JsonExtensions.cs
- Git tree state: captured
- Evidence fingerprint: 3b6283235b5488496e66538edb0fc04bd4a419d4304eda50322722cae8a8dfc2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
