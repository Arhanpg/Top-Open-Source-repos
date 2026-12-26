# GoogleCloudPlatform/crashlytics-logs-to-datadog

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/crashlytics-logs-to-datadog
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T09:04:27+00:00

## Project purpose

This document discusses how to export Firebase Crashlytics logs from BigQuery tables to Datadog.

## Why this project is used

This document discusses how to export Firebase Crashlytics logs from BigQuery tables to Datadog.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/google/cloud/solutions/bqtodatadog/accumulator/GroupByBatchSize.java, src/main/java/com/google/cloud/solutions/bqtodatadog/BigQueryToDatadogPipeline.java, src/main/java/com/google/cloud/solutions/bqtodatadog/BigQueryToDatadogPipelineOptions.java, src/main/java/com/google/cloud/solutions/bqtodatadog/SendBigQueryTableRowToDatadog.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/crashlytics-logs-to-datadog/blob/main/README.md
- README SHA: fcfe79bbce44024e98411a46e3b5a152f138831f
- Manifests: build.gradle
- Sampled source files: src/main/java/com/google/cloud/solutions/bqtodatadog/accumulator/GroupByBatchSize.java, src/main/java/com/google/cloud/solutions/bqtodatadog/BigQueryToDatadogPipeline.java, src/main/java/com/google/cloud/solutions/bqtodatadog/BigQueryToDatadogPipelineOptions.java, src/main/java/com/google/cloud/solutions/bqtodatadog/SendBigQueryTableRowToDatadog.java
- Git tree state: captured
- Evidence fingerprint: c5ebb5fc969eb3882408a2a645e04170b6d67754e96f2ac0bf12045a5ea74576

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
