# microsoft/Aion-Instruct-Preview-Sample

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Aion-Instruct-Preview-Sample
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T09:02:10+00:00

## Project purpose

A WinUI 3 desktop chat app that runs against the **AionInstructPreview** on-device language model on ARM64 Snapdragon, x64 Intel Lunar Lake, and x64 AMD Ryzen AI Copilot+ PCs. Text chunks stream into the bubble as they're generated; app-observed first-update latency and updates/sec are shown under each reply. A progress update is not an exact tokenizer token.

## Why this project is used

Sample app showing on-device language model inference with the Aion Instruct Preview Framework on Windows Copilot+ PCs.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: PowerShell, C#
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: AionImageDescriptionClient.cs, AionInstructClient.cs, AionTextIntelligenceClient.cs, App.xaml.cs

## Setup and usage

- Quickstart: This sample requires SDK NuGet **1.1.1** and framework **1.1.0.0** or newer
- Quickstart: (**1.1.0.2** or newer on AMD). Use Bootstrap.ps1
- Quickstart: with a release containing those versions. If that release is not available yet, supply matching
- Quickstart: framework MSIX and NuGet build artifacts; Bootstrap rejects older incompatible releases.
- Quickstart: For development-signed artifacts, trust the supplied public development
- Quickstart: certificate as directed by your build provider, install the MSIX with Add-AppxPackage, and put
- Quickstart: the matching candidate NuGet in nuget-local before building. SDK build scripts are not included
- Quickstart: in this sample repository.

## Limitations and caveats

- Developer validation limitations: > This package is exclusively for developer validation of the new Aion Instruct model stack. It
- Developer validation limitations: > is not for end-user or customer use. Do not ship any part of this package to end consumers.
- Developer validation limitations: The package contains the final Aion Instruct model planned for release with Windows, but the
- Developer validation limitations: validation package is not the final Windows delivery.
- Developer validation limitations: - **Preliminary performance.** Performance measured with this preview is not representative of
- Developer validation limitations: the final Windows release. Runtime and integration optimizations are still underway.
- Developer validation limitations: - **Hardware support.** ARM64 Snapdragon, x64 Intel Lunar Lake, and x64 AMD Ryzen AI are
- Developer validation limitations: supported for this validation package. AMD requires framework **1.1.0.2** or newer.

## Evidence and provenance

- README: https://github.com/microsoft/Aion-Instruct-Preview-Sample/blob/main/README.md
- README SHA: e9328d4d997193add03912b9fe1d4da9e8eeb708
- Manifests: none
- Sampled source files: AionImageDescriptionClient.cs, AionInstructClient.cs, AionTextIntelligenceClient.cs, App.xaml.cs
- Git tree state: captured
- Evidence fingerprint: 56aff39703e89c470af4aa8feb1c27c14acb45223ed963c8d075a611d7b7041d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
