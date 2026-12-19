# microsoft/AttackSurfaceAnalyzer

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AttackSurfaceAnalyzer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T18:46:45+00:00

## Project purpose

Attack Surface Analyzer is a Microsoft developed open source security tool that analyzes the attack surface of a target system and reports on potential security vulnerabilities introduced during the installation of software or system misconfiguration.

## Why this project is used

Attack Surface Analyzer can help you analyze your operating system's security configuration for changes during software installation.

## Core features

- New Blazor GUI with Rule Authoring and Testing Sandbox: New Blazor GUI with Rule Authoring and Testing Sandbox
  - Evidence: README.md#New Features in 2.3
- New Collectors: New Collectors
  - Evidence: README.md#New Features in 2.3
- Improved collection and analysis performance.: Improved collection and analysis performance.
  - Evidence: README.md#New Features in 2.3
- Support for C# 10/.NET 6: Support for C# 10/.NET 6
  - Evidence: README.md#New Features in 2.3
- File system (static snapshot and live monitoring available): File system (static snapshot and live monitoring available)
  - Evidence: README.md#Core Features
- User accounts: User accounts
  - Evidence: README.md#Core Features
- Network Ports: Network Ports
  - Evidence: README.md#Core Features
- Firewall Settings: Firewall Settings
  - Evidence: README.md#Core Features
- Wifi Networks: Wifi Networks
  - Evidence: README.md#Core Features
- Cryptographic Keys: Cryptographic Keys
  - Evidence: README.md#Core Features
- TPM Information: TPM Information
  - Evidence: README.md#Core Features

## Technology stack

- Languages: C#, HTML, CSS, PowerShell, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Lib/Collectors/BaseCollector.cs, Lib/Collectors/BaseCompare.cs, Lib/Collectors/BaseMonitor.cs, Lib/Collectors/CertificateCollector.cs

## Setup and usage

No setup information established.

## Limitations and caveats

- Reporting Security Issues: Security issues and bugs should be reported privately, via email, to the Microsoft Security
- Reporting Security Issues: Response Center (MSRC) at secure@microsoft.com. You should
- Reporting Security Issues: receive a response within 24 hours. If for some reason you do not, please follow up via
- Reporting Security Issues: email to ensure we received your original message. Further information, including the
- Reporting Security Issues: MSRC PGP key, can be found in
- Reporting Security Issues: the Security TechCenter.

## Evidence and provenance

- README: https://github.com/microsoft/AttackSurfaceAnalyzer/blob/main/README.md
- README SHA: a8617680466b1971eada5892d987c272cc7529c5
- Manifests: Tools/Docker/AsaDetonatorLinux/Dockerfile, Tools/Docker/AsaDetonatorWindows/Dockerfile
- Sampled source files: Lib/Collectors/BaseCollector.cs, Lib/Collectors/BaseCompare.cs, Lib/Collectors/BaseMonitor.cs, Lib/Collectors/CertificateCollector.cs
- Git tree state: captured
- Evidence fingerprint: 70233a56f4d4f55565608049d3b8c59cef52b18dc32d74e0b03405e3e858f842

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
