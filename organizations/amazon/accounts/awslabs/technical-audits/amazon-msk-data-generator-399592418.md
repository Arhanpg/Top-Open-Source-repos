# awslabs/amazon-msk-data-generator

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-msk-data-generator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T17:08:10+00:00

## Project purpose

MSK Data Generator is a translation of the *awesome* Voluble Apache Kafka data generator from Clojure to Java. (Link in Resources Section below)

## Why this project is used

Data generator for Amazon MSK

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: build-helper-maven-plugin, connect-api, javafaker, junit-jupiter-engine, maven-assembly-plugin, maven-compiler-plugin, maven-surefire-plugin, msk-data-generator, slf4j-log4j12, snakeyaml
- Build/package tools: Docker build configuration, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazonaws/mskdatagen/core/CompileGeneratorStrategies.java, src/main/java/com/amazonaws/mskdatagen/core/CompileRetireStrategy.java, src/main/java/com/amazonaws/mskdatagen/core/Context.java, src/main/java/com/amazonaws/mskdatagen/core/ContextCreator.java

## Setup and usage

- Getting Started: MSK Data Generator can be deployed in a variety of ways including:
- Getting Started: * Deploying in a container running in Elastic Container Service
- Getting Started: * Deploying as a Kafka Connect source connector in MSK Connect

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-msk-data-generator/blob/main/README.md
- README SHA: f96284696e9dc7c0505f65bef319d19a13f42944
- Manifests: pom.xml, connect-distributed-docker/Dockerfile
- Sampled source files: src/main/java/com/amazonaws/mskdatagen/core/CompileGeneratorStrategies.java, src/main/java/com/amazonaws/mskdatagen/core/CompileRetireStrategy.java, src/main/java/com/amazonaws/mskdatagen/core/Context.java, src/main/java/com/amazonaws/mskdatagen/core/ContextCreator.java
- Git tree state: captured
- Evidence fingerprint: 7c9548962a22c29b33631d9f786924f1e142a7cd4ac59e45d6753a968c77f18d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
