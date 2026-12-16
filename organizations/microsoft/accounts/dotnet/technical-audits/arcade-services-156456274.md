# dotnet/arcade-services

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/arcade-services
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-16T21:52:07+00:00

## Project purpose

This repo is home of the services that help us construct .NET. Mainly, you can find the **Product Construction Service** (previously *Maestro*) dependency flow system and the Darc CLI tool.

## Why this project is used

Home to .NET's dependency flow system & tooling

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, PowerShell, HTML, Shell, Bicep, Python, CMake, CSS, Dockerfile, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Maestro/Maestro.Data/ApplicationUser.cs, src/Maestro/Maestro.Data/ApplicationUserPersonalAccessToken.cs, src/Maestro/Maestro.Data/BuildAssetRegistryContext.cs, src/Maestro/Maestro.Data/BuildAssetRegistryInstallationLookup.cs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/dotnet/arcade-services/blob/main/README.md
- README SHA: 75a86bf1625f961d6746be433aa206e4a5ff9b78
- Manifests: src/ProductConstructionService/ProductConstructionService.Api/Dockerfile
- Sampled source files: src/Maestro/Maestro.Data/ApplicationUser.cs, src/Maestro/Maestro.Data/ApplicationUserPersonalAccessToken.cs, src/Maestro/Maestro.Data/BuildAssetRegistryContext.cs, src/Maestro/Maestro.Data/BuildAssetRegistryInstallationLookup.cs
- Git tree state: captured
- Evidence fingerprint: 6d39be41f7db6158580265049200d6d5c67fb78fdb085196e9c308b2ec7770d6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
