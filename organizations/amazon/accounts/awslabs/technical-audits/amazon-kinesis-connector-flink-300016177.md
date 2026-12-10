# awslabs/amazon-kinesis-connector-flink

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-kinesis-connector-flink
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-10T12:56:58+00:00

## Project purpose

This is a fork of the official Apache Flink Kinesis Connector.

## Why this project is used

This is a fork of the Apache Flink Kinesis connector adding Enhanced Fanout support for Flink 1.8/1.11 on KDA.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-kinesis-aggregator, amazon-kinesis-client, amazon-kinesis-connector-flink, amazon-kinesis-connector-flink-parent, amazon-kinesis-producer, amazon-kinesis-sql-connector-flink, aws-java-sdk-bom, aws-java-sdk-cloudwatch, aws-java-sdk-dynamodb, aws-java-sdk-kinesis, aws-java-sdk-kms, aws-java-sdk-s3, aws-java-sdk-sts, bom, dynamodb-streams-kinesis-adapter, flink-connectors, flink-core, flink-runtime_${scala.binary.version}, flink-streaming-java_${scala.binary.version}, flink-table-api-java-bridge_${scala.binary.version}, flink-table-common, flink-table-runtime-blink_${scala.binary.version}, flink-test-utils-junit, flink-test-utils_${scala.binary.version}, flink-tests, guava, httpclient, httpcore, jackson-annotations, jackson-core, jackson-databind, jackson-dataformat-cbor, jacoco-maven-plugin, jaxb-api, kinesis, maven-checkstyle-plugin, maven-shade-plugin, maven-surefire-plugin, netty-nio-client, sts
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: amazon-kinesis-connector-flink/src/main/java/software/amazon/kinesis/connectors/flink/config/AWSConfigConstants.java, amazon-kinesis-connector-flink/src/main/java/software/amazon/kinesis/connectors/flink/config/ConsumerConfigConstants.java, amazon-kinesis-connector-flink/src/main/java/software/amazon/kinesis/connectors/flink/config/ProducerConfigConstants.java, amazon-kinesis-connector-flink/src/main/java/software/amazon/kinesis/connectors/flink/FixedKinesisPartitioner.java

## Setup and usage

- Quickstart: You no longer need to build the Kinesis Connector from source.
- Quickstart: Add the following dependency to your project to start using the connector.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-kinesis-connector-flink/blob/master/README.md
- README SHA: bd787a3d98078d7094954ce0133f7e92b0f32051
- Manifests: pom.xml, amazon-kinesis-connector-flink/pom.xml, amazon-kinesis-sql-connector-flink/pom.xml
- Sampled source files: amazon-kinesis-connector-flink/src/main/java/software/amazon/kinesis/connectors/flink/config/AWSConfigConstants.java, amazon-kinesis-connector-flink/src/main/java/software/amazon/kinesis/connectors/flink/config/ConsumerConfigConstants.java, amazon-kinesis-connector-flink/src/main/java/software/amazon/kinesis/connectors/flink/config/ProducerConfigConstants.java, amazon-kinesis-connector-flink/src/main/java/software/amazon/kinesis/connectors/flink/FixedKinesisPartitioner.java
- Git tree state: captured
- Evidence fingerprint: 3fb947cb61820427e121e8e97d44b422ec5c36d5374e10a85ea6ecc5987c148a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
