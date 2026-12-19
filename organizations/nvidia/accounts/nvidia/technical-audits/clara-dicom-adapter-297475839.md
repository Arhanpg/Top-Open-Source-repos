# NVIDIA/clara-dicom-adapter

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/clara-dicom-adapter
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:34:33+00:00

## Project purpose

Designed for the Clara Deploy SDK, the Clara DICOM Adapter implements the necessary DICOM services for interoperability between Clara and other medical devices. The Clara DICOM Adapter allows you to send/receive DICOM objects using standard DICOM protocols and interpret standard DICOM part-10 formats.

## Why this project is used

DICOM Adapter is a component of the Clara Deploy SDK which facilitates integration with DICOM compliant systems, enables ingestion of imaging data, helps triggering of jobs with configurable rules and offers pushing the output of jobs to PACS  systems.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, Shell, Dockerfile, Mustache
- Frameworks/libraries: Unknown / not established
- Dependency names: pydicom, pylint
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/API/AssemblyInfo.cs, src/API/BaseApplicationEntity.cs, src/API/ClaraApplicationEntity.cs, src/API/DestinationApplicationEntity.cs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/clara-dicom-adapter/blob/main/README.md
- README SHA: 13fffebfacff9d9b24f26e61fe39af8d93e4d1a9
- Manifests: Dockerfile, test/dicom-test-pipeline/Dockerfile, test/dicom-test-pipeline/requirements.txt
- Sampled source files: src/API/AssemblyInfo.cs, src/API/BaseApplicationEntity.cs, src/API/ClaraApplicationEntity.cs, src/API/DestinationApplicationEntity.cs
- Git tree state: captured
- Evidence fingerprint: 31404eb1998a389b2ce48718b2463001cf0748d916ed10595d74b213ab94f5ea

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
