# SAP/opensearch-otlp-receiver

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/opensearch-otlp-receiver
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:43:47+00:00

## Project purpose

> **Status: Proof of Concept.** This project is not production-ready. APIs, index mappings, and configuration settings may change without notice.

## Why this project is used

A Plugin that embeds OTLP ingestion directly into OpenSearch, letting OpenTelemetry SDKs and Collectors send traces, metrics, and logs without an intermediary like Data Prepper.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/org/opensearch/plugin/otlp/common/Cancellable.java, src/main/java/org/opensearch/plugin/otlp/document/ExponentialHistogramDataPointDocument.java, src/main/java/org/opensearch/plugin/otlp/document/GaugeDataPointDocument.java, src/main/java/org/opensearch/plugin/otlp/document/HistogramDataPointDocument.java

## Setup and usage

- Quick start with Docker: A ready-to-use Docker Compose setup is provided in the samples/ directory:
- Quick start with Docker: docker compose -f samples/docker-compose.yml up
- Quick start with Docker: This starts OpenSearch (with the plugin installed), OpenSearch Dashboards, and an OpenTelemetry Collector preconfigured to forward to the plugin.

## Limitations and caveats

- Limitations: - This project is a proof of concept and is not production-ready.
- Limitations: - Only tested with OpenSearch 3.9.0.
- Limitations: - Service-map v2 currently covers instrumented service-to-service edges and leaf
- Limitations: services. Synthesized database, messaging, and external dependency nodes are
- Security / Disclosure: If you find any bug that may be a security problem, please follow our instructions at in our security policy on how to report it. Please do not create GitHub issues for security-related doubts or problems.

## Evidence and provenance

- README: https://github.com/SAP/opensearch-otlp-receiver/blob/main/README.md
- README SHA: 98a8dfaf781dcad93a5053269407b034215a86bd
- Manifests: build.gradle
- Sampled source files: src/main/java/org/opensearch/plugin/otlp/common/Cancellable.java, src/main/java/org/opensearch/plugin/otlp/document/ExponentialHistogramDataPointDocument.java, src/main/java/org/opensearch/plugin/otlp/document/GaugeDataPointDocument.java, src/main/java/org/opensearch/plugin/otlp/document/HistogramDataPointDocument.java
- Git tree state: captured
- Evidence fingerprint: d502a45446044ecec1c6465cc1da8270f0e179572777a7e79e6bb3f386215d8d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
