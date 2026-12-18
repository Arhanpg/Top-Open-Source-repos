# GoogleCloudPlatform/auto-data-tokenize

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/auto-data-tokenize
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T23:48:53+00:00

## Project purpose

This document discusses how to identify and tokenize data with an automated data transformation pipeline to detect sensitive data like personally identifiable information (PII), using Cloud Data Loss Prevention (Cloud DLP) and Cloud KMS. De-identification techniques like encryption lets you preserve the utility of your data for joining or analytics while reducing the risk of handling the data by obfuscating the raw sensitive identifiers.

## Why this project is used

Identify and tokenize sensitive data automatically using Cloud DLP and Dataflow

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/google/cloud/solutions/autotokenize/common/AvroSchemaToCatalogSchema.java, src/main/java/com/google/cloud/solutions/autotokenize/common/ByteValueConverter.java, src/main/java/com/google/cloud/solutions/autotokenize/common/CsvIO.java, src/main/java/com/google/cloud/solutions/autotokenize/common/CsvRowFlatRecordConvertors.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/auto-data-tokenize/blob/main/README.md
- README SHA: 82821b0484bb578e524548ea3983ea475e461a41
- Manifests: build.gradle
- Sampled source files: src/main/java/com/google/cloud/solutions/autotokenize/common/AvroSchemaToCatalogSchema.java, src/main/java/com/google/cloud/solutions/autotokenize/common/ByteValueConverter.java, src/main/java/com/google/cloud/solutions/autotokenize/common/CsvIO.java, src/main/java/com/google/cloud/solutions/autotokenize/common/CsvRowFlatRecordConvertors.java
- Git tree state: captured
- Evidence fingerprint: f42d20f93d4ac796d7ba04294bf02315cf27f26b755671224d3a17214742cb52

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
