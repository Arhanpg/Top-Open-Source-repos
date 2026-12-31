# GoogleCloudPlatform/df-ml-anomaly-detection

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/df-ml-anomaly-detection
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:52:05+00:00

## Project purpose

This repo provides a reference implementation of a Cloud Dataflow streaming pipelines that integrates with BigQuery ML, Cloud AI Platform, and AutoML (coming soon!) to perform anomaly detection use case as part of real time AI pattern. It contains reference implementations for the following real time anomaly detection use cases:

## Why this project is used

Streaming Anomaly Detection Solution by using Pub/Sub, Dataflow, BQML & Cloud DLP

## Core features

- Added processing timestamp.: Added processing timestamp.
  - Evidence: README.md#Feature Extraction After Aggregation
- Group by destination subnet and subscriberId: Group by destination subnet and subscriberId
  - Evidence: README.md#Feature Extraction After Aggregation
- Number of approximate unique IP: Number of approximate unique IP
  - Evidence: README.md#Feature Extraction After Aggregation
- Number of approximate unique port: Number of approximate unique port
  - Evidence: README.md#Feature Extraction After Aggregation
- Number of unique records: Number of unique records
  - Evidence: README.md#Feature Extraction After Aggregation
- Max, min, avg txBytes: Max, min, avg txBytes
  - Evidence: README.md#Feature Extraction After Aggregation
- Max, min, avg rxBytes: Max, min, avg rxBytes
  - Evidence: README.md#Feature Extraction After Aggregation
- Max, min, avg duration: Max, min, avg duration
  - Evidence: README.md#Feature Extraction After Aggregation

## Technology stack

- Languages: Java, Jupyter Notebook, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/google/solutions/df/log/aggregations/common/AvgCombineFn.java, src/main/java/com/google/solutions/df/log/aggregations/common/BQWriteTransform.java, src/main/java/com/google/solutions/df/log/aggregations/common/CentroidVector.java, src/main/java/com/google/solutions/df/log/aggregations/common/ClusterDataMapElement.java

## Setup and usage

- Quick Start: [](https://console.cloud.google.com/cloudshell/editor?cloudshell_git_repo=https://github.com/GoogleCloudPlatform/df-ml-anomaly-detection.git)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/df-ml-anomaly-detection/blob/main/README.md
- README SHA: 26e522574924ad06f059a26b248465b8091d319f
- Manifests: build.gradle
- Sampled source files: src/main/java/com/google/solutions/df/log/aggregations/common/AvgCombineFn.java, src/main/java/com/google/solutions/df/log/aggregations/common/BQWriteTransform.java, src/main/java/com/google/solutions/df/log/aggregations/common/CentroidVector.java, src/main/java/com/google/solutions/df/log/aggregations/common/ClusterDataMapElement.java
- Git tree state: captured
- Evidence fingerprint: a2ce40c5821c3682d5be13b7ca09d9ebd2bbc355082ca8481d0cd6001a5c324a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
