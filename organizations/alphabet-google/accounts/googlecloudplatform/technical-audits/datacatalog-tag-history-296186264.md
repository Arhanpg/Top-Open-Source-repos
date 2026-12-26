# GoogleCloudPlatform/datacatalog-tag-history

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/datacatalog-tag-history
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:25:07+00:00

## Project purpose

Historical metadata of your data-warehouse is a treasure trove to discover not just insights about changing data patterns, but also quality and user behavior. The challenge is Data Catalog keeps a single version of metadata for fast searchability.

## Why this project is used

Historical metadata of your data warehouse is a treasure trove to discover not just insights about changing data patterns, but also quality and user behaviour. This solution creates Data Catalog Tags history in BigQuery since Data Catalog keeps only the latest version of metadata for fast searchability.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: auto-value, auto-value-annotations, beam-runners-direct-java, beam-runners-google-cloud-dataflow-java, beam-sdks-java-core, beam-sdks-java-extensions-protobuf, beam-sdks-java-io-google-cloud-platform, datacatalog-tag-history, exec-maven-plugin, flogger, flogger-system-backend, google-cloud-datacatalog, google-extensions, guava, hamcrest-all, jacoco-maven-plugin, json-path, jsonassert, junit, libraries-bom, maven-compiler-plugin, maven-jar-plugin, maven-shade-plugin, maven-surefire-plugin, mockito-all, protobuf-bom, protobuf-java, protobuf-java-util, protoc-jar-maven-plugin, slf4j-api, slf4j-jdk14, sonar-maven-plugin, surefire-junit47, truth, truth-java8-extension
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/google/cloud/solutions/catalogtagrecording/CatalogTagConverter.java, src/main/java/com/google/cloud/solutions/catalogtagrecording/CatalogTagRecordingPipeline.java, src/main/java/com/google/cloud/solutions/catalogtagrecording/DataCatalogService.java, src/main/java/com/google/cloud/solutions/catalogtagrecording/EntityTagOperationRecordExtractor.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: * This implementation handles only the operations listed below.
- Limitations: * Single Data Catalog operation creates multiple tag record entries due to multiple AuditLog events
- Limitations: * The tool polls the Data Catalog service for Entry/Tag information, as the audit logs don't contain change-information. This can result in some changes to an Entry/Tags getting missed.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/datacatalog-tag-history/blob/master/README.md
- README SHA: e12fbbee9de3c6925f8ba08b20aeb300efa537b2
- Manifests: pom.xml
- Sampled source files: src/main/java/com/google/cloud/solutions/catalogtagrecording/CatalogTagConverter.java, src/main/java/com/google/cloud/solutions/catalogtagrecording/CatalogTagRecordingPipeline.java, src/main/java/com/google/cloud/solutions/catalogtagrecording/DataCatalogService.java, src/main/java/com/google/cloud/solutions/catalogtagrecording/EntityTagOperationRecordExtractor.java
- Git tree state: captured
- Evidence fingerprint: c1433c8c59537e6d778c5c0c9924315974e44880191da99671725946bfbaa460

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
