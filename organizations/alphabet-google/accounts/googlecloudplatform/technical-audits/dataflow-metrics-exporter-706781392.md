# GoogleCloudPlatform/dataflow-metrics-exporter

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/dataflow-metrics-exporter
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T23:55:08+00:00

## Project purpose

> Command line tool to fetch the dataflow job metrics, estimates job cost and stores the results in the output store (i.e bigquery or file system)

## Why this project is used

CLI tool to collect dataflow resource & execution metrics and export  to either BigQuery or Google Cloud Storage.  Tool will be useful to compare & visualize the metrics while benchmarking the dataflow pipelines using various data formats, resource configurations etc

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: auto-value, checkstyle, dataflow-metrics-exporter, exec-maven-plugin, failsafe, google-api-services-dataflow, google-cloud-bigquery, google-cloud-dataflow, google-cloud-monitoring, google-cloud-storage, hamcrest-core, hamcrest-library, jcommander, junit, libraries-bom, maven-checkstyle-plugin, maven-jar-plugin, maven-shade-plugin, mockito-core, slf4j-api, slf4j-simple, spotless-maven-plugin
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/google/cloud/dfmetrics/commands/Command.java, src/main/java/com/google/cloud/dfmetrics/commands/CommandFactory.java, src/main/java/com/google/cloud/dfmetrics/commands/MetricsFetcherCommand.java, src/main/java/com/google/cloud/dfmetrics/commands/package-info.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/dataflow-metrics-exporter/blob/main/README.md
- README SHA: 2cd7d2fb78021501c3c7b5a97c263df5bf79e3a4
- Manifests: pom.xml
- Sampled source files: src/main/java/com/google/cloud/dfmetrics/commands/Command.java, src/main/java/com/google/cloud/dfmetrics/commands/CommandFactory.java, src/main/java/com/google/cloud/dfmetrics/commands/MetricsFetcherCommand.java, src/main/java/com/google/cloud/dfmetrics/commands/package-info.java
- Git tree state: captured
- Evidence fingerprint: 15cc934f8945e7c352d06c91e9351fb7741791304ae593549376c2fb3e030119

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
