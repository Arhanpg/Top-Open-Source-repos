# dotnet/reproducible-builds

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/reproducible-builds
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T18:42:56+00:00

## Project purpose

﻿# DotNet.ReproducibleBuilds

## Why this project is used

Best practices for build reproducibility with MSBuild

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/DotNet.ReproducibleBuilds.Isolated/HostFxrResolver.cs, src/DotNet.ReproducibleBuilds.Isolated/ValidateGlobalJsonSdkVersion.cs

## Setup and usage

- Usage: Add the following to your Directory.Build.props file so all projects in your solution have the package added -- use the latest package version.
- Usage: MSBuild 17.8 is required to generate binaries that can be fully reproduced. You'll need Visual Studio 2022 17.8 and/or .NET 8.0.100 SDK. You'll get a warning
- Usage: if you're using a lower version.
- Usage: Prerelease packages are available on the following NuGet feed:
- Usage: https://pkgs.dev.azure.com/dotnet/Projects/_packaging/ReproducibleBuilds/nuget/v3/index.json
- Usage: Add the following to the top of your projects or to Directory.Build.props:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/dotnet/reproducible-builds/blob/main/README.md
- README SHA: 032f431c2601526f74cc4fcf733a212b31737146
- Manifests: none
- Sampled source files: src/DotNet.ReproducibleBuilds.Isolated/HostFxrResolver.cs, src/DotNet.ReproducibleBuilds.Isolated/ValidateGlobalJsonSdkVersion.cs
- Git tree state: captured
- Evidence fingerprint: 5840358cef1cd135aff4aac9171219681e4fd0a4fc211e99d2c16f37c60c622e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
