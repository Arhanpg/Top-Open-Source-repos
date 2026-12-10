# awslabs/amazon-kinesis-connector-flink-state-migrator

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-kinesis-connector-flink-state-migrator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-10T13:00:18+00:00

## Project purpose

This library helps you upgrade your Apache Flink applications, without dropping state, from the Amazon Kinesis Connector (i.e. the package software.amazon.kinesis.connectors) to the Apache Flink Kinesis connector (org.apache.flink.streaming.connectors.kinesis). This will be necessary, for instance, if you are looking to upgrade your Flink Runtime from Flink 1.8/1.11 to Flink 1.13+.

## Why this project is used

Migrate from Amazon Kinesis Connector (Flink 1.8/11) to Apache Flink Kinesis connector (Flink 1.13+)

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-kinesis-connector-flink-state-migrator, amazon-kinesis-connector-flink-state-migrator-parent, assertj-core, flink-connector-base, flink-connector-kinesis, flink-runtime, flink-streaming-java, flink-table-api-java-bridge, flink-test-utils-junit, junit-jupiter-api, lombok, mockito-core, mockito-junit-jupiter
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: amazon-kinesis-connector-flink-state-migrator/src/main/java/software/amazon/kinesis/connectors/flink/FlinkKinesisConsumerMigrator.java, amazon-kinesis-connector-flink-state-migrator/src/main/java/software/amazon/kinesis/connectors/flink/migrator/FlinkKinesisConsumerMigratorFunctionInitializationContext.java, amazon-kinesis-connector-flink-state-migrator/src/main/java/software/amazon/kinesis/connectors/flink/migrator/FlinkKinesisConsumerMigratorOperatorStateStore.java, amazon-kinesis-connector-flink-state-migrator/src/main/java/software/amazon/kinesis/connectors/flink/migrator/FlinkKinesisConsumerMigratorUtil.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-kinesis-connector-flink-state-migrator/blob/main/README.md
- README SHA: 4d7e286b20801d221bc82bf1d936532a6d77a9da
- Manifests: pom.xml, amazon-kinesis-connector-flink-state-migrator/pom.xml
- Sampled source files: amazon-kinesis-connector-flink-state-migrator/src/main/java/software/amazon/kinesis/connectors/flink/FlinkKinesisConsumerMigrator.java, amazon-kinesis-connector-flink-state-migrator/src/main/java/software/amazon/kinesis/connectors/flink/migrator/FlinkKinesisConsumerMigratorFunctionInitializationContext.java, amazon-kinesis-connector-flink-state-migrator/src/main/java/software/amazon/kinesis/connectors/flink/migrator/FlinkKinesisConsumerMigratorOperatorStateStore.java, amazon-kinesis-connector-flink-state-migrator/src/main/java/software/amazon/kinesis/connectors/flink/migrator/FlinkKinesisConsumerMigratorUtil.java
- Git tree state: captured
- Evidence fingerprint: fac79c052b9f3e07d2b66f2369763152d854b63f3ff9cbbd136bfd6fdd1d924f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
