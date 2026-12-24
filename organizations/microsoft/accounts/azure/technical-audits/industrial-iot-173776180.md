# Azure/Industrial-IoT

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Industrial-IoT
- Default branch: preview
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:29:40+00:00

## Project purpose

Microsoft OPC Publisher allows you to discover and operate OPC UA enabled industrial assets.

## Why this project is used

OPC Publisher

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, PowerShell, Python, Batchfile, Shell, Bicep, Go Template, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: samples/Netcap/src/Extensions.cs, samples/Netcap/src/Gateway.cs, samples/Netcap/src/Netcap.cs, samples/Netcap/src/Pcap.cs

## Setup and usage

No setup information established.

## Limitations and caveats

- Supported releases and support policy: Our releases are tagged following semantic versioning (“semver”) conventions. Minor and patch releases do not break backwards compatibility. Releases not shown in the table (e.g., 2.4.x, 2.5.x, 2.6.x, 2.7.x) are out of support already.
- Supported releases and support policy: | Release (tag) | Last release (tag) | End of support | Successor (tag) | Update instructions |
- Supported releases and support policy: |--------------------|--------------------|----------------|-----------------------|---------------------|
- Supported releases and support policy: | OPC Publisher 2.8 | 2.8.7 | 12/15/2023 | OPC Publisher 2.9 | N/A |
- Supported releases and support policy: | OPC Publisher 2.9 | 2.9.19 | 11/10/2026 | OPC Publisher 3.0 | Migration Path |
- Supported releases and support policy: | OPC Publisher 3.0 | 3.0.0 | TBD (Community support) | N/A | 2.9 to 3.0 |
- Supported releases and support policy: We only support the latest patch version of a release which per semantic versioning convention is identified by the 3rd part of the version string.
- Supported releases and support policy: If you are using a container image with a major.minor version tag that is supported per above table, but a patch version lower than the latest patch version, you need to update your images to the latest version to ensure secure operation and take advantage of the latest fixes. If you unexpectedly encounter bugs and require help, please ensure you a

## Evidence and provenance

- README: https://github.com/Azure/Industrial-IoT/blob/preview/readme.md
- README SHA: 2ecd65f82772ab845bde8f40506904d6044ab556
- Manifests: deploy/kubernetes/debug/Dockerfile, samples/Netcap/src/Dockerfile
- Sampled source files: samples/Netcap/src/Extensions.cs, samples/Netcap/src/Gateway.cs, samples/Netcap/src/Netcap.cs, samples/Netcap/src/Pcap.cs
- Git tree state: captured
- Evidence fingerprint: 89e25fcc1685482b546022ee247cab6bd082e57697f13577ce1190d542ec16d2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
