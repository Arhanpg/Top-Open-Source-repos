# aws/eventbridge-kafka-connector

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/eventbridge-kafka-connector
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T23:57:40+00:00

## Project purpose

This Kafka *sink* connector for Amazon EventBridge allows you to send events (records) from one or multiple Kafka topic(s) to the specified event bus, including useful features such as:

## Why this project is used

Kafka sink connector for Amazon EventBridge to send events (records) from Kafka topic(s) to the specified EventBridge event bus

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: apache-client, assertj-core, auth-crt, awaitility, aws-crt-client, bom, cloudevents-core, cloudevents-json-jackson, commons-codec, commons-lang3, commons-logging, connect-api, connect-json, equalsverifier, eventbridge, eventbridgev2, fmt-maven-plugin, git-commit-id-maven-plugin, google-java-format, hamcrest, http-client-spi, jackson-bom, jacoco-maven-plugin, json-path, json-path-assert, json-smart, jsonassert, junit-jupiter, kafka-clients, kafka-connect-maven-plugin, kafka-eventbridge-sink, license-maven-plugin, logback-classic, maven-failsafe-plugin, maven-shade-plugin, maven-surefire-plugin, mockito-core, mockito-junit-jupiter, netty-nio-client, s3, slf4j-api, sqs, sts, testcontainers, testcontainers-bom, testcontainers-junit-jupiter
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/software/amazon/event/kafkaconnector/auth/EventBridgeAwsCredentialsProviderFactory.java, src/main/java/software/amazon/event/kafkaconnector/batch/DefaultEventBridgeBatching.java, src/main/java/software/amazon/event/kafkaconnector/batch/EventBridgeBatchingStrategy.java, src/main/java/software/amazon/event/kafkaconnector/batch/SingletonEventBridgeBatching.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Contributing and Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/eventbridge-kafka-connector/blob/main/README.md
- README SHA: 5085df5fc7b41a590f3edff0207a6e05ba2766f0
- Manifests: pom.xml
- Sampled source files: src/main/java/software/amazon/event/kafkaconnector/auth/EventBridgeAwsCredentialsProviderFactory.java, src/main/java/software/amazon/event/kafkaconnector/batch/DefaultEventBridgeBatching.java, src/main/java/software/amazon/event/kafkaconnector/batch/EventBridgeBatchingStrategy.java, src/main/java/software/amazon/event/kafkaconnector/batch/SingletonEventBridgeBatching.java
- Git tree state: captured
- Evidence fingerprint: 717748f16517d1ceecf58d182fe32b17322f80132e9c57076c75c8322284d58a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
