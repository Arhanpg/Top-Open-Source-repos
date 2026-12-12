# amazon-archives/dynamodb-janusgraph-storage-backend

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/dynamodb-janusgraph-storage-backend
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T17:04:34+00:00

## Project purpose

> JanusGraph: Distributed Graph Database is a scalable graph database optimized for > storing and querying graphs containing hundreds of billions of vertices and > edges distributed across a multi-machine cluster. JanusGraph is a transactional > database that can support thousands of concurrent users executing complex > graph traversals in real time. -- JanusGraph Homepage

## Why this project is used

The Amazon DynamoDB Storage Backend for JanusGraph

## Core features

- AWS managed authentication and authorization.: AWS managed authentication and authorization.
  - Evidence: README.md#Features
- Configure table prefix to allow multiple graphs to be stored in a single: Configure table prefix to allow multiple graphs to be stored in a single
  - Evidence: README.md#Features
- Full graph traversals with rate limited table scans.: Full graph traversals with rate limited table scans.
  - Evidence: README.md#Features
- Flexible data model allows configuration between single-item and: Flexible data model allows configuration between single-item and
  - Evidence: README.md#Features
- Test graph locally with DynamoDB Local.: Test graph locally with DynamoDB Local.
  - Evidence: README.md#Features
- Integrated with JanusGraph metrics.: Integrated with JanusGraph metrics.
  - Evidence: README.md#Features
- JanusGraph 0.2.0 and TinkerPop 3.2.6 compatibility.: JanusGraph 0.2.0 and TinkerPop 3.2.6 compatibility.
  - Evidence: README.md#Features
- Upgrade compatibility from Titan 1.0.0.: Upgrade compatibility from Titan 1.0.0.
  - Evidence: README.md#Features

## Technology stack

- Languages: Java, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-java-sdk-core, aws-java-sdk-dynamodb, commons-codec, commons-collections, commons-configuration, commons-io, commons-lang, commons-lang3, commons-logging, docker-maven-plugin, download-maven-plugin, dynamodb-janusgraph-storage-backend, exec-maven-plugin, findbugs, findbugs-maven-plugin, gremlin-core, guava, hamcrest-core, jackson-core, jackson-databind, jackson-dataformat-cbor, janusgraph-core, janusgraph-test, jsr305, junit, junit-benchmarks, log4j, lombok, maven-checkstyle-plugin, maven-compiler-plugin, maven-dependency-plugin, maven-enforcer-plugin, maven-failsafe-plugin, maven-pmd-plugin, maven-resources-plugin, maven-surefire-plugin, metrics-core, metrics-ganglia, metrics-graphite, mockito-all, mockito-core, objenesis, opencsv, process-exec-maven-plugin, slf4j-api, slf4j-log4j12
- Build/package tools: Docker build configuration, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazon/janusgraph/diskstorage/dynamodb/AbstractDynamoDbStore.java, src/main/java/com/amazon/janusgraph/diskstorage/dynamodb/AwsStore.java, src/main/java/com/amazon/janusgraph/diskstorage/dynamodb/BackendDataModel.java, src/main/java/com/amazon/janusgraph/diskstorage/dynamodb/BackendNotFoundException.java

## Setup and usage

- Getting Started: This example populates a JanusGraph database backed by DynamoDB Local using
- Getting Started: Marvel Universe Social Graph.
- Getting Started: The graph has a vertex per comic book character with an edge to each of the
- Getting Started: comic books in which they appeared.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/dynamodb-janusgraph-storage-backend/blob/master/README.md
- README SHA: a961fb8a8ea80efc3feb37ea4d7a6749859cd05c
- Manifests: pom.xml, src/test/resources/dynamodb-janusgraph-docker/Dockerfile, src/test/resources/dynamodb-local-docker/Dockerfile
- Sampled source files: src/main/java/com/amazon/janusgraph/diskstorage/dynamodb/AbstractDynamoDbStore.java, src/main/java/com/amazon/janusgraph/diskstorage/dynamodb/AwsStore.java, src/main/java/com/amazon/janusgraph/diskstorage/dynamodb/BackendDataModel.java, src/main/java/com/amazon/janusgraph/diskstorage/dynamodb/BackendNotFoundException.java
- Git tree state: captured
- Evidence fingerprint: c0ef77b11fc0dbc85a90bb3f54b211645d2f08a462031e1a4d8bfcf5fe1845ae

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
