# GoogleCloudPlatform/bigquery-data-lineage

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/bigquery-data-lineage
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:19:28+00:00

## Project purpose

Learn more on Data lineage for a datawarehouse

## Why this project is used

Reference implementation for real-time Data Lineage tracking for BigQuery using Audit Logs, ZetaSQL and Dataflow.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell, Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: auto-value, auto-value-annotations, beam-runners-direct-java, beam-runners-google-cloud-dataflow-java, beam-sdks-java-core, beam-sdks-java-io-google-cloud-platform, bigquery-data-lineage, commons-text, exec-maven-plugin, flogger, flogger-system-backend, google-cloud-bigquery, google-cloud-datacatalog, google-extensions, gson, guava, hamcrest-all, jacoco-maven-plugin, json-path, jsonassert, junit, libraries-bom, maven-compiler-plugin, maven-jar-plugin, maven-shade-plugin, maven-surefire-plugin, mockito-all, protobuf-java, protoc-jar-maven-plugin, slf4j-api, slf4j-jdk14, sonar-maven-plugin, surefire-junit47, truth, truth-java8-extension, truth-proto-extension, zetasql-client, zetasql-jni-channel
- Build/package tools: Docker build configuration, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/google/cloud/solutions/datalineage/BigQuerySqlParser.java, src/main/java/com/google/cloud/solutions/datalineage/converter/BigQuerySchemaConverter.java, src/main/java/com/google/cloud/solutions/datalineage/converter/CompositeLineageTableRowMapper.java, src/main/java/com/google/cloud/solutions/datalineage/converter/CompositeLineageToTagConverter.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/bigquery-data-lineage/blob/master/README.md
- README SHA: bfb01aafd0da018816df695924d1eb60746d90d7
- Manifests: Dockerfile, pom.xml
- Sampled source files: src/main/java/com/google/cloud/solutions/datalineage/BigQuerySqlParser.java, src/main/java/com/google/cloud/solutions/datalineage/converter/BigQuerySchemaConverter.java, src/main/java/com/google/cloud/solutions/datalineage/converter/CompositeLineageTableRowMapper.java, src/main/java/com/google/cloud/solutions/datalineage/converter/CompositeLineageToTagConverter.java
- Git tree state: captured
- Evidence fingerprint: b070471f5528a6915e7df148f4868e4e2fcae6da90c149e6f0bace486c7e64e5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
