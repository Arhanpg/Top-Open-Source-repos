# GoogleCloudPlatform/bigquery-data-importer

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/bigquery-data-importer
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:17:20+00:00

## Project purpose

The purpose of this tool is to import raw CSV (or CSV-like) data in GCS to BigQuery.

## Why this project is used

A tool to import large datasets to BigQuery with automatic schema detection.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/google/cloud/healthcare/config/CsvConfiguration.java, src/main/java/com/google/cloud/healthcare/config/GcpConfiguration.java, src/main/java/com/google/cloud/healthcare/decompress/BaseHandler.java, src/main/java/com/google/cloud/healthcare/decompress/CompressionAlgorithm.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: * Right now this tool processes standard CSVs (i.e. follows
- Limitations: RFC4180) and CSV-like files which
- Limitations: have meaningful record and field separators (meaning can be written as
- Limitations: regular expressions in Advanced mode).
- Limitations: * This tool takes one file at a time, but you can zip or tar multiple files
- Limitations: for the tool to process.
- Limitations: * All files are required to have headers, which will be used as column names
- Limitations: in BigQuery, headers will be transformed into proper format accepted by

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/bigquery-data-importer/blob/master/README.md
- README SHA: edcd3a0223446697f97d59c733538961e831744a
- Manifests: build.gradle
- Sampled source files: src/main/java/com/google/cloud/healthcare/config/CsvConfiguration.java, src/main/java/com/google/cloud/healthcare/config/GcpConfiguration.java, src/main/java/com/google/cloud/healthcare/decompress/BaseHandler.java, src/main/java/com/google/cloud/healthcare/decompress/CompressionAlgorithm.java
- Git tree state: captured
- Evidence fingerprint: f4d6fe3fa6bbbe324a5d2ee6e74eff8dce8a3ce22d2a1a3aecf8cbc74bb4c1fe

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
