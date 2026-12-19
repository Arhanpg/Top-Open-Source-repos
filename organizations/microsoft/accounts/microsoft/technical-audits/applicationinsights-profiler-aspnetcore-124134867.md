# microsoft/ApplicationInsights-Profiler-AspNetCore

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/ApplicationInsights-Profiler-AspNetCore
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T00:11:09+00:00

## Project purpose

Welcome to the home page of Microsoft Application Insights Profiler for ASP.NET Core. Enable profiler, integrate seamlessly with your Application Insights resource, and unlock powerful Code Optimizations for your .NET applications.

## Why this project is used

Application Insights Profiler sample and documentation

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Getting Started: > ⚠️ These instructions are for **ASP.NET Core applications**. For **Worker Services**, refer to this example. If you are using **OpenTelemetry** instead of **application insights SDK**, please go to Azure Monitor OpenTelemetry Profiler.
- Getting Started: 1. **Create a New Application**
- Getting Started: 1. **Add NuGet Packages**
- Getting Started: dotnet add package Microsoft.ApplicationInsights.AspNetCore --version 2.23.0
- Getting Started: dotnet add package Microsoft.ApplicationInsights.Profiler.AspNetCore
- Getting Started: 1. **Enable Application Insights Profiler**
- Getting Started: Modify Startup.cs or Program.cs to include:
- Getting Started: public void ConfigureServices(IServiceCollection services)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/ApplicationInsights-Profiler-AspNetCore/blob/main/README.md
- README SHA: 0a1cc928bdb5e3f8d06d3a0ffaed9ba2529be959
- Manifests: examples/EnableServiceProfilerCLR2_1/Dockerfile, examples/EnableServiceProfilerForAzureFunction/Dockerfile, examples/EnableServiceProfilerForContainerApp/Dockerfile, examples/EnableServiceProfilerForContainerAppNet6/dockerfile, examples/EnableServiceProfilerNet7/dockerfile, examples/HostingStartupCLR3/Dockerfile
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: c00194692564d39289820ef7d70cf6a02ead572e487fd5d17ed289dbd54b15fd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
