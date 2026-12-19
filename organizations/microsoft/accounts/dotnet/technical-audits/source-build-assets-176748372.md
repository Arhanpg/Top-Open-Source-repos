# dotnet/source-build-assets

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/source-build-assets
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:28:37+00:00

## Project purpose

This repository contains source, tools, and infrastructure for auxilary packages required to build .NET from source. This repository is often referred to as SBRP.

## Why this project is used

This repository contains source, tools, and infrastructure for auxilary packages required to build .NET from source. This repository is often referred to as SBRP.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: IL Assembly, C#, HTML, Shell, PowerShell, CSS, JavaScript, Python, CMake, F#, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/externalPackages/patches/extract-patches.sh, src/packageSourceGenerator/PackageSourceGeneratorTask/AddSbrpAttribute.cs, src/packageSourceGenerator/PackageSourceGeneratorTask/GenerateProject.cs, src/packageSourceGenerator/PackageSourceGeneratorTask/GetPackageItems.cs

## Setup and usage

No setup information established.

## Limitations and caveats

- Supported Platforms: .NET source build currently only supports Linux but generating reference and text-only packages
- Supported Platforms: is supported on both Windows and Unix based operating systems.

## Evidence and provenance

- README: https://github.com/dotnet/source-build-assets/blob/main/README.md
- README SHA: 3c4be77e4b01077c49be45ceaf614bdcc734c280
- Manifests: none
- Sampled source files: src/externalPackages/patches/extract-patches.sh, src/packageSourceGenerator/PackageSourceGeneratorTask/AddSbrpAttribute.cs, src/packageSourceGenerator/PackageSourceGeneratorTask/GenerateProject.cs, src/packageSourceGenerator/PackageSourceGeneratorTask/GetPackageItems.cs
- Git tree state: captured
- Evidence fingerprint: 947e82f2aead0445cb78949dd2e1cb5930a040c1bd3a5723370f37a10765489d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
