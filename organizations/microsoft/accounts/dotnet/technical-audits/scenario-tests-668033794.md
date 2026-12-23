# dotnet/scenario-tests

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/scenario-tests
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:23:23+00:00

## Project purpose

This repository contains a basic test harness and set of scenario tests designed to execute on an installed .NET SDK. 'Installed' might mean an extracted .NET SDK archive, or a .NET SDK,installed from an msi, pkg, deb package, etc. The goal is to provide a set of tests which are independent of development repository assumptions or restrictions, and which exercise large swaths of product functionality.

## Why this project is used

Scenario testing for installed .NET Core SDKs

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, PowerShell, C#, Python, CMake, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Microsoft.DotNet.ScenarioTests.Common/ExecuteHelper.cs, src/Microsoft.DotNet.ScenarioTests.Common/OperatingSystemFinder.cs, src/Microsoft.DotNet.ScenarioTests.Common/ProcessHangDiagnostics.cs, src/Microsoft.DotNet.ScenarioTests.Common/Program.cs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/dotnet/scenario-tests/blob/main/README.md
- README SHA: 9ac41571397654c397682d98a70f43155c4f1bd4
- Manifests: none
- Sampled source files: src/Microsoft.DotNet.ScenarioTests.Common/ExecuteHelper.cs, src/Microsoft.DotNet.ScenarioTests.Common/OperatingSystemFinder.cs, src/Microsoft.DotNet.ScenarioTests.Common/ProcessHangDiagnostics.cs, src/Microsoft.DotNet.ScenarioTests.Common/Program.cs
- Git tree state: captured
- Evidence fingerprint: 987d91193189cdc795da883f73ce244000da1604c38bea51c8bda2580eae692c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
