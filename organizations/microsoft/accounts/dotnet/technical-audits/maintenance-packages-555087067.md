# dotnet/maintenance-packages

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/maintenance-packages
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T23:59:01+00:00

## Project purpose

This repo contains packages that are in maintenance and primarily updated for security servicing, as opposed to new features. They were previously hosted in repos or branches that are no longer active.

## Why this project is used

Repository that hosts packages from the .NET platform whose original home/branch is not building any longer.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, 1C Enterprise, PowerShell, Shell, TSQL, IL Assembly, Python, CMake, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Common/src/CoreLib/Interop/Windows/Kernel32/Interop.FileTypes.cs, src/Common/src/CoreLib/Interop/Windows/Kernel32/Interop.GetFileType_SafeHandle.cs, src/Common/src/CoreLib/Interop/Windows/Kernel32/Interop.SetThreadErrorMode.cs, src/Common/src/CoreLib/Microsoft/Win32/SafeHandles/SafeLibraryHandle.cs

## Setup and usage

No setup information established.

## Limitations and caveats

- Package support policy: This repo follows the .NET Release policies document for release, servicing and support rules.
- Package support policy: For additional, specific rules that belong to this repo, please consult Package support policy for maintenance-packages.

## Evidence and provenance

- README: https://github.com/dotnet/maintenance-packages/blob/main/README.md
- README SHA: f540c0363fcd5ca0e2d9c416b446bc19d421e620
- Manifests: none
- Sampled source files: src/Common/src/CoreLib/Interop/Windows/Kernel32/Interop.FileTypes.cs, src/Common/src/CoreLib/Interop/Windows/Kernel32/Interop.GetFileType_SafeHandle.cs, src/Common/src/CoreLib/Interop/Windows/Kernel32/Interop.SetThreadErrorMode.cs, src/Common/src/CoreLib/Microsoft/Win32/SafeHandles/SafeLibraryHandle.cs
- Git tree state: captured
- Evidence fingerprint: 659546590a305e4a249edd570686f11389e72e9e3688134838b75b6c09eedde1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
