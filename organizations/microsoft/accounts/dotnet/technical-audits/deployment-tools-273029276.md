# dotnet/deployment-tools

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/deployment-tools
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-10T12:57:39+00:00

## Project purpose

This repo contains the code to build the .NET deployment tools and installers for all supported platforms, as well as the sources to .NET deployment tools.

## Why this project is used

This repo contains the code to build the .NET deployment tools and installers for all supported platforms, as well as the sources to .NET deployment tools.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, Shell, PowerShell, CMake, C++, C, Python, Batchfile, Awk
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/clickonce/launcher/Constants.cs, src/clickonce/launcher/HostFinder.cs, src/clickonce/launcher/LauncherException.cs, src/clickonce/launcher/Logger.cs

## Setup and usage

No setup information established.

## Limitations and caveats

- Reporting security issues and security bugs: Security issues and bugs should be reported privately, via email, to the Microsoft Security Response Center (MSRC) . You should receive a response within 24 hours. If for some reason you do not, please follow up via email to ensure we received your original message. Further information, including the MSRC PGP key, can be found in the Security TechC
- Reporting security issues and security bugs: Also see info about related Microsoft .NET Core and ASP.NET Core Bug Bounty Program.

## Evidence and provenance

- README: https://github.com/dotnet/deployment-tools/blob/main/README.md
- README SHA: 82406924b8e4121e7fbf691c805c7e0871d17147
- Manifests: src/clickonce/native/CMakeLists.txt, src/clickonce/native/projects/CMakeLists.txt, src/clickonce/native/projects/NetCoreCheck/CMakeLists.txt, src/clickonce/native/projects/NetCoreCheck/CA/CMakeLists.txt, src/clickonce/native/projects/NetCoreCheck/EXE/CMakeLists.txt
- Sampled source files: src/clickonce/launcher/Constants.cs, src/clickonce/launcher/HostFinder.cs, src/clickonce/launcher/LauncherException.cs, src/clickonce/launcher/Logger.cs
- Git tree state: captured
- Evidence fingerprint: 97119ec6e7e3c88a9e15f34b35cc09b2763677202cd146510053ebc3882df932

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
