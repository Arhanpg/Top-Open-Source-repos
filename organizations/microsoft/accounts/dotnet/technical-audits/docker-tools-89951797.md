# dotnet/docker-tools

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/docker-tools
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T08:53:58+00:00

## Project purpose

This is a repo to house some common tools for use in the various .NET Docker repos.

## Why this project is used

This is a repo to house some common tools for our various docker repos.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, PowerShell, Shell, Python, CMake, Batchfile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Common/IProcessRunner.cs, src/Common/ProcessRunner.cs, src/GitAutomation.AzureDevOps/AuthenticationHandler.cs, src/GitAutomation.AzureDevOps/AzureDevOpsClient.cs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/dotnet/docker-tools/blob/main/README.md
- README SHA: 2bbd4d49c4ffdc01bd2f091aa5eec3f21e804b1d
- Manifests: eng/tests/pipeline-validation/1.0/nanoserver-1809/amd64/Dockerfile, eng/tests/pipeline-validation/1.0/noble/amd64/Dockerfile, eng/tests/pipeline-validation/1.0/noble/arm64v8/Dockerfile, src/ImageBuilder.Models.Examples/Tree/src/aspnet/1.0/Dockerfile, src/ImageBuilder.Models.Examples/Tree/src/base/1.0/Dockerfile, src/ImageBuilder.Models.Examples/Tree/src/runtime/1.0/Dockerfile
- Sampled source files: src/Common/IProcessRunner.cs, src/Common/ProcessRunner.cs, src/GitAutomation.AzureDevOps/AuthenticationHandler.cs, src/GitAutomation.AzureDevOps/AzureDevOpsClient.cs
- Git tree state: captured
- Evidence fingerprint: b631e3fdc2d31214831638fe00f0ecd74add45f5dfd809d22e0652c39643a4b4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
