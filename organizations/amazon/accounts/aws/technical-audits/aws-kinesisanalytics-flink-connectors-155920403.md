# aws/aws-kinesisanalytics-flink-connectors

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-kinesisanalytics-flink-connectors
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:35:15+00:00

## Project purpose

This repository contains various Apache Flink connectors to connect to [AWS Kinesis][kinesis] data sources and sinks.

## Why this project is used

This library contains various Apache Flink connectors to connect to AWS data sources and sinks.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: assertj-core, aws-java-sdk-iam, aws-java-sdk-kinesis, aws-java-sdk-sts, aws-kinesisanalytics-flink, flink-streaming-java_${scala.binary.version}, jacoco-maven-plugin, logback-classic, maven-compiler-plugin, maven-shade-plugin, mockito-core, testng
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazonaws/services/kinesisanalytics/flink/connectors/config/AWSConfigConstants.java, src/main/java/com/amazonaws/services/kinesisanalytics/flink/connectors/config/ProducerConfigConstants.java, src/main/java/com/amazonaws/services/kinesisanalytics/flink/connectors/exception/FlinkKinesisFirehoseException.java, src/main/java/com/amazonaws/services/kinesisanalytics/flink/connectors/exception/RecordCouldNotBeBuffered.java

## Setup and usage

- Quickstart: Configure and instantiate a FlinkKinesisFirehoseProducer:
- Quickstart: Properties config = new Properties();
- Quickstart: outputProperties.setProperty(ConsumerConfigConstants.AWS_REGION, region);
- Quickstart: FlinkKinesisFirehoseProducer sink = new FlinkKinesisFirehoseProducer<>(streamName, new SimpleStringSchema(), config);
- Getting Started: Follow the [example instructions][example] to create an end to end application:
- Getting Started: - Write data into a [Kinesis Data Stream][kds]
- Getting Started: - Process the streaming data using [Kinesis Data Analytics][kda]
- Getting Started: - Write the results to a [Kinesis Firehose][firehose] using the FlinkKinesisFirehoseProducer

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-kinesisanalytics-flink-connectors/blob/master/README.md
- README SHA: da7379d68309b7a6b1ae093f2d49a899a1e18ddd
- Manifests: pom.xml
- Sampled source files: src/main/java/com/amazonaws/services/kinesisanalytics/flink/connectors/config/AWSConfigConstants.java, src/main/java/com/amazonaws/services/kinesisanalytics/flink/connectors/config/ProducerConfigConstants.java, src/main/java/com/amazonaws/services/kinesisanalytics/flink/connectors/exception/FlinkKinesisFirehoseException.java, src/main/java/com/amazonaws/services/kinesisanalytics/flink/connectors/exception/RecordCouldNotBeBuffered.java
- Git tree state: captured
- Evidence fingerprint: 54245df5a924f01a804f33a39445511299db5469fd1657eef07210178f7a9f64

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
