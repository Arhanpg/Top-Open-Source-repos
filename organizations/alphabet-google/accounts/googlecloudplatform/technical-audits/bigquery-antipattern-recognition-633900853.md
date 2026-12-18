# GoogleCloudPlatform/bigquery-antipattern-recognition

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/bigquery-antipattern-recognition
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:08:45+00:00

## Project purpose

This utility scans a BigQuery SQL in search for several possible anti-patterns. Anti-patterns are specific SQL syntaxes that in some cases might cause performance impact.

## Why this project is used

Utility to identify and rewrite common anti patterns in BigQuery SQL syntax

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, HCL, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: bigquery-antipattern-recognition, bigquery-antipattern-recognition-tool, commons-cli, commons-lang3, google-cloud-bigquery, google-cloud-storage, grpc-api, grpc-context, grpc-core, grpc-stub, jackson-dataformat-yaml, jib-maven-plugin, junit, libraries-bom, maven-assembly-plugin, maven-jar-plugin, netty-buffer, opencsv, protobuf-javalite, slf4j-api, slf4j-simple, spotless-maven-plugin, spring-boot-starter-test, spring-boot-starter-web, zetasql-client, zetasql-toolkit-core
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: bigquery-antipattern-recognition/src/main/java/com/google/zetasql/toolkit/antipattern/Main.java, bigquery-antipattern-recognition/src/main/java/com/google/zetasql/toolkit/antipattern/analyzer/visitors/joinorder/JoinOrderVisitor.java, bigquery-antipattern-recognition/src/main/java/com/google/zetasql/toolkit/antipattern/analyzer/visitors/joinorder/JoinScanVisitor.java, bigquery-antipattern-recognition/src/main/java/com/google/zetasql/toolkit/antipattern/AntiPatternApplication.java

## Setup and usage

- Quick Start Docker: To run the tool use the cloud shell terminal. It has all the
- Quick Start JAR: For easier deployment and management, Docker is the recommended approach for
- Quick Start JAR: running the tool. However, if Docker is unavailable, running with a JAR file
- Quick Start JAR: To run the tool use the cloud shell terminal. It has all the

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/bigquery-antipattern-recognition/blob/main/README.md
- README SHA: 3a0c98cea1ef69dea6a5fc09d04f000e38f35f6c
- Manifests: pom.xml, bigquery-antipattern-recognition/pom.xml
- Sampled source files: bigquery-antipattern-recognition/src/main/java/com/google/zetasql/toolkit/antipattern/Main.java, bigquery-antipattern-recognition/src/main/java/com/google/zetasql/toolkit/antipattern/analyzer/visitors/joinorder/JoinOrderVisitor.java, bigquery-antipattern-recognition/src/main/java/com/google/zetasql/toolkit/antipattern/analyzer/visitors/joinorder/JoinScanVisitor.java, bigquery-antipattern-recognition/src/main/java/com/google/zetasql/toolkit/antipattern/AntiPatternApplication.java
- Git tree state: captured
- Evidence fingerprint: 616dedbffb92cad2c5e6ed7cfc078a48f89d108c7ffb2c7aa5d53481ec960d2d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
