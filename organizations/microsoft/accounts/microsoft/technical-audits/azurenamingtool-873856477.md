# microsoft/AzureNamingTool

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AzureNamingTool
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:49:13+00:00

## Project purpose

The Azure Naming Tool was created to help administrators define and manage their naming conventions, while providing a simple interface for users to generate a compliant name. The tool was developed using a naming pattern based on Microsoft's best practices. Once an administrator has defined the organizational components, users can use the tool to generate a name for the desired Azure resource.

## Why this project is used

The Azure Naming Tool is a .NET 8 Blazor application, with a RESTful API. The UI consists of several pages to allow the configuration and generation of Azure Resource names. The API provides a programmatic interface for the functionality.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HTML, C#, CSS, Bicep, Dockerfile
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

- README: https://github.com/microsoft/AzureNamingTool/blob/main/README.md
- README SHA: 2818f55a9733c9e05d786833c9d43ff833daefef
- Manifests: src/Dockerfile
- Sampled source files: src/Attributes/ApiKeyAttribute.cs, src/Attributes/CustomHeaderSwaggerAttribute.cs, src/Attributes/RateFilter.cs, src/Controllers/AdminController.cs
- Git tree state: captured
- Evidence fingerprint: db730047602c846b320b45ca5bbcb2abe5dfa205ae50990e22bfe3a3d11c758d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
