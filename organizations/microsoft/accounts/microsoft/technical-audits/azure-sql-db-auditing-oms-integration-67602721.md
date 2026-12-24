# microsoft/Azure-SQL-DB-auditing-OMS-integration

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Azure-SQL-DB-auditing-OMS-integration
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:34:44+00:00

## Project purpose

OMS and Event Hubs have been added as built-in auditing targets alongside Blob storage. This new capability can reduce your auditing costs and is much more reliable than using the sync application. For further information and instructions please visit https://docs.microsoft.com/azure/sql-database/sql-database-auditing#subheading-2

## Why this project is used

A sync application that utilizes OMS public APIs to push SQL audit logs into OMS for advanced log consumption and analysis capabilities.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/XEL2OMS/HttpException.cs, src/XEL2OMS/OmsIngestionApi.cs, src/XEL2OMS/Program.cs, src/XEL2OMS/Properties/AssemblyInfo.cs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/Azure-SQL-DB-auditing-OMS-integration/blob/master/README.md
- README SHA: 2f16429fccac0b8e9bf54400776c868d2c5c140d
- Manifests: none
- Sampled source files: src/XEL2OMS/HttpException.cs, src/XEL2OMS/OmsIngestionApi.cs, src/XEL2OMS/Program.cs, src/XEL2OMS/Properties/AssemblyInfo.cs
- Git tree state: captured
- Evidence fingerprint: 841b111aeda24b8e7723692e4fd1bd6239422e154a7f604fae94a1f0d5652c25

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
