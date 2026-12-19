# dotnet/platform-compat

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/platform-compat
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:37:39+00:00

## Project purpose

This project has been replaced by analzyers that are built into the .NET SDK:

## Why this project is used

Roslyn analyzer that finds usages of APIs that will throw PlatformNotSupportedException on certain platforms.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, PowerShell, Shell, CMake, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/dep-helper/DeprecationHelperScanner.cs, src/dep-helper/DeprecationReporter.cs, src/dep-helper/Program.cs, src/dep-index/Program.cs

## Setup and usage

- Usage: In order to use it, install the NuGet package Microsoft.DotNet.Analyzers.Compatibility.
- Usage of .NET Core and .NET Standard APIs that throw PlatformNotSupportedException: See PC001 for more details.
- Usage of .NET Standard 2.0 APIs missing from .NET Framework 4.6.1: See PC002 for more details.
- Usage of deprecated APIs: See DEXXX files in the docs folder for more details.

## Limitations and caveats

- Platform Compatibility Analyzer: This project has been replaced by analzyers that are built into the .NET SDK:
- Platform Compatibility Analyzer: * Spec: Platform compatibility analzyer
- Platform Compatibility Analyzer: * Spec: Better obsoletion
- Platform Compatibility Analyzer: * Announcement: Platform compatibility analzyer
- Platform Compatibility Analyzer: As such, it's archived.
- Platform Compatibility Analyzer: [](https://dev.azure.com/dnceng/public/_build/latest?definitionId=449&branchName=master&view=logs) [](https://dev.azure.com/dnceng/public/_build/latest?definitionId=449&branchName=master&view=logs)
- Platform Compatibility Analyzer: This tool provides Roslyn analyzers that
- Platform Compatibility Analyzer: find usages of .NET Core & .NET Standard APIs that are problematic on specific

## Evidence and provenance

- README: https://github.com/dotnet/platform-compat/blob/master/README.md
- README SHA: 5fead52a02301bc8d981a5b0250a2803ade282ba
- Manifests: none
- Sampled source files: src/dep-helper/DeprecationHelperScanner.cs, src/dep-helper/DeprecationReporter.cs, src/dep-helper/Program.cs, src/dep-index/Program.cs
- Git tree state: captured
- Evidence fingerprint: 1cb37805eb34a836638a2fdfcdc359102961b9e86d4560f17ec8f0431da2b509

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
