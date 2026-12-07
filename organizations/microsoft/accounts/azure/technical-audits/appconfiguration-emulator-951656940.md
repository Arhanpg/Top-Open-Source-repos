# Azure/AppConfiguration-Emulator

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/AppConfiguration-Emulator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-07T16:11:48+00:00

## Project purpose

The Azure App Configuration Emulator is a local development tool that provides a lightweight implementation of the Azure App Configuration service. This emulator allows developers to test and develop applications locally without requiring an active Azure subscription or connection to the cloud service.

## Why this project is used

The Azure App Configuration emulator is a tool that allows you to run Azure App Configuration locally, enabling development and testing without needing to connect to Azure. It's perfect for projects like .NET Aspire and other local development scenarios.

## Core features

- **Local Azure App Configuration API**: Emulates the Azure App Configuration REST API: **Local Azure App Configuration API**: Emulates the Azure App Configuration REST API
  - Evidence: README.md#Features
- **Web UI**: Provides a web-based interface for managing configuration settings: **Web UI**: Provides a web-based interface for managing configuration settings
  - Evidence: README.md#Features
- **Multiple Authentication Methods**: Supports HMAC and anonymous authentication: **Multiple Authentication Methods**: Supports HMAC and anonymous authentication
  - Evidence: README.md#Features
- **Configuration Snapshots**: Supports creating and managing configuration snapshots: **Configuration Snapshots**: Supports creating and managing configuration snapshots
  - Evidence: README.md#Features
- **Cross-platform**: Runs on Windows, macOS, and Linux: **Cross-platform**: Runs on Windows, macOS, and Linux
  - Evidence: README.md#Features

## Technology stack

- Languages: C#, TypeScript, CSS, HTML, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @azure/app-configuration, @azure/app-configuration-provider, @types/react, @types/react-dom, @vitejs/plugin-react, axios, react, react-dom, react-router-dom, typescript, vite
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Azure.AppConfiguration.Emulator.Authentication.Anonymous/AnonymousCredentialValidator.cs, src/Azure.AppConfiguration.Emulator.Authentication.Anonymous/AnonymousOptions.cs, src/Azure.AppConfiguration.Emulator.Authentication.Anonymous/ServiceCollectionExtensions.cs, src/Azure.AppConfiguration.Emulator.Authentication.EntraId/AuthorizationProvider.cs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/AppConfiguration-Emulator/blob/main/README.md
- README SHA: 00a10af92361ad75a45962ee043b2f36f027bf2f
- Manifests: Dockerfile, examples/javascript-sdk/package.json, src/Azure.AppConfiguration.Emulator.UI/ClientApp/package.json
- Sampled source files: src/Azure.AppConfiguration.Emulator.Authentication.Anonymous/AnonymousCredentialValidator.cs, src/Azure.AppConfiguration.Emulator.Authentication.Anonymous/AnonymousOptions.cs, src/Azure.AppConfiguration.Emulator.Authentication.Anonymous/ServiceCollectionExtensions.cs, src/Azure.AppConfiguration.Emulator.Authentication.EntraId/AuthorizationProvider.cs
- Git tree state: captured
- Evidence fingerprint: 26f19c8e43ee165bd861d58e13a4581617059b33e9029d80ea7a210bf1798d34

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
