# dotnet/dotnet-docker

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/dotnet-docker
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T03:04:04+00:00

## Project purpose

.NET is a general purpose development platform maintained by Microsoft and the .NET community on GitHub. It is cross-platform, supports Windows, macOS, and Linux, and can be used in device, cloud, and embedded/IoT scenarios.

## Why this project is used

Official container images for .NET

## Core features

- dotnet/sdk: .NET SDK: dotnet/sdk: .NET SDK
  - Evidence: README.md#Featured Repos
- dotnet/aspnet: ASP.NET Core Runtime: dotnet/aspnet: ASP.NET Core Runtime
  - Evidence: README.md#Featured Repos
- dotnet/runtime: .NET Runtime: dotnet/runtime: .NET Runtime
  - Evidence: README.md#Featured Repos
- dotnet/runtime-deps: .NET Runtime Dependencies: dotnet/runtime-deps: .NET Runtime Dependencies
  - Evidence: README.md#Featured Repos
- dotnet/monitor: .NET Monitor Tool: dotnet/monitor: .NET Monitor Tool
  - Evidence: README.md#Featured Repos
- dotnet/samples: .NET Samples: dotnet/samples: .NET Samples
  - Evidence: README.md#Featured Repos

## Technology stack

- Languages: C#, Dockerfile, PowerShell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .github/extensions/branch-manager/web/app.js, .github/extensions/branch-manager/web/port.js, .github/extensions/branch-manager/web/util.js, eng/announcement-templates/Render.cs

## Setup and usage

- Usage: The .NET Docker samples show various ways to use .NET and Docker together. See Introduction to .NET and Docker to learn more.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/dotnet/dotnet-docker/blob/main/README.md
- README SHA: a0d711e2d7fb9baa39c53f0da67806317207af1b
- Manifests: samples/AspNetCoreNativeAot/Dockerfile, samples/AspNetCoreRazorApp/Dockerfile, samples/ConsoleApp/Dockerfile, samples/ConsoleAppSelfContained/Dockerfile, samples/ConsoleAppWithGlobalization/Dockerfile, samples/MultiProjectApp/Dockerfile
- Sampled source files: .github/extensions/branch-manager/web/app.js, .github/extensions/branch-manager/web/port.js, .github/extensions/branch-manager/web/util.js, eng/announcement-templates/Render.cs
- Git tree state: captured
- Evidence fingerprint: decfd66a2edef74f9eaa76924d016ed2be524c65f73ebdd08e9c285d130462a3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
