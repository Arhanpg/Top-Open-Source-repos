# GoogleCloudPlatform/dlp-rdb-bq-import

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/dlp-rdb-bq-import
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:16:50+00:00

## Project purpose

This is a PoC to use dataflow and DLP api to securely tokenize and import data from a relational database to big Query. The instructions below describe how to use this pipeline with a sample SQL Server database created in GKE and use of DLP template to tokenize PII data before it's persisted in Big Query.

## Why this project is used

Relational Database Import to Big Query with Dataflow and DLP API

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TSQL, Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/google/swarm/sqlserver/migration/BQReidentificationPipeline.java, src/main/java/com/google/swarm/sqlserver/migration/common/BigQueryTableDestination.java, src/main/java/com/google/swarm/sqlserver/migration/common/BigQueryTableRowDoFn.java, src/main/java/com/google/swarm/sqlserver/migration/common/BQReIdentificationPipelineOptions.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/dlp-rdb-bq-import/blob/master/README.md
- README SHA: a1a3e4b5b8ca17dc182e27730d92e3e64a572f57
- Manifests: build.gradle
- Sampled source files: src/main/java/com/google/swarm/sqlserver/migration/BQReidentificationPipeline.java, src/main/java/com/google/swarm/sqlserver/migration/common/BigQueryTableDestination.java, src/main/java/com/google/swarm/sqlserver/migration/common/BigQueryTableRowDoFn.java, src/main/java/com/google/swarm/sqlserver/migration/common/BQReIdentificationPipelineOptions.java
- Git tree state: captured
- Evidence fingerprint: 2d8fdd621b09a64d18199d821e50d759a21ef5e8094080bc2733cee9cdfc9245

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
