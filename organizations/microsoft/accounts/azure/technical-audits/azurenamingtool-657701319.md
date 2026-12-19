# Azure/AzureNamingTool

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/AzureNamingTool
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T00:08:53+00:00

## Project purpose

The Azure Naming Tool was created to help administrators define and manage their naming conventions, while providing a simple interface for users to generate a compliant name. The tool was developed using a naming pattern based on Microsoft's best practices. Once an administrator has defined the organizational components, users can use the tool to generate a name for the desired Azure resource.

## Why this project is used

The Azure Naming Tool is a .NET 10 Blazor application with a RESTful API for generating and validating Azure resource names. Features include SQLite database support, drag-and-drop configuration, Azure tenant validation, and API V2 with bulk operations.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, HTML, CSS, JavaScript, PowerShell, Bicep, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Attributes/ApiKeyAttribute.cs, src/Attributes/CustomHeaderSwaggerAttribute.cs, src/Attributes/RateFilter.cs, src/Controllers/AdminController.cs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/AzureNamingTool/blob/main/README.md
- README SHA: c3a8b8b3da4a30b4f5329ae0b47207c0b40c4aa1
- Manifests: src/Dockerfile
- Sampled source files: src/Attributes/ApiKeyAttribute.cs, src/Attributes/CustomHeaderSwaggerAttribute.cs, src/Attributes/RateFilter.cs, src/Controllers/AdminController.cs
- Git tree state: captured
- Evidence fingerprint: 062bc843d54d7ef85fbd0a66c68d7536ecd840d9da8540332914664ee8d1fa12

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
