# aws-solutions/streaming-data-solution-for-amazon-kinesis-and-amazon-msk

- Company: Amazon
- Account: aws-solutions
- Repository: https://github.com/aws-solutions/streaming-data-solution-for-amazon-kinesis-and-amazon-msk
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:22:39+00:00

## Project purpose

---

## Why this project is used

A solutions that automatically configures the AWS services necessary to easily capture, store, process, and deliver streaming data. This solution helps you solve for real-time streaming use cases like capturing high volume application logs, analyzing clickstream data, continuously delivering to a data lake, and more.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Python, JavaScript, Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/aws-servicecatalogappregistry-alpha, @aws-solutions-constructs/aws-apigateway-kinesisstreams, @aws-solutions-constructs/aws-apigateway-lambda, @aws-solutions-constructs/aws-kinesisfirehose-s3, @aws-solutions-constructs/aws-kinesisstreams-lambda, @types/babel__traverse, @types/jest, @types/node, @types/prettier, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, amazon-kinesis-client, amazon-kinesis-producer, auth, avro, aws-cdk, aws-cdk-lib, aws-java-sdk-core, aws-kda-flink-ml, aws-kinesisanalytics-runtime, aws-kpl-demo, cdk-nag, commons-compress, commons-io, crhelper, eslint-config-prettier, eslint-plugin-prettier, flink-connector-kinesis, flink-java, flink-json, flink-streaming-java, fs, gson, guava, jest, json, kafka-clients, maven-compiler-plugin, maven-shade-plugin, netty-nio-client, prettier, protobuf-java, schema-registry-serde, slf4j-reload4j, slf4j-simple, snappy-java, source-map-support, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest, Maven project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: deployment/cdk-solution-helper/index.js, source/lambda/kds-lambda-consumer/index.js, source/lambda/msk-lambda-consumer/index.js, source/lambda/msk-lambda-kdf/index.js

## Setup and usage

No setup information established.

## Limitations and caveats

- Known issues: - For the options that use Amazon Kinesis Data Analytics, we recommend stopping the application or studio notebook before you delete the stack.
- Known issues: If it is running during the stack deletion, its status will change to Updating, and you might see some errors when CloudFormation tries to delete resources such as AWS::KinesisAnalyticsV2::ApplicationCloudWatchLoggingOption and Custom::VpcConfiguration (a custom resource that configures the application to connect to a virtual private cloud).

## Evidence and provenance

- README: https://github.com/aws-solutions/streaming-data-solution-for-amazon-kinesis-and-amazon-msk/blob/main/README.md
- README SHA: 1dbf78ffe5a0f0b10bf8d13cc3ae0e672efc4e37
- Manifests: source/package.json, deployment/cdk-solution-helper/package.json, source/kinesis/kda-flink-ml/pom.xml, source/kinesis/kpl-demo/pom.xml, source/lambda/cloud9-setup/requirements.txt, source/lambda/kda-vpc-config/requirements.txt
- Sampled source files: deployment/cdk-solution-helper/index.js, source/lambda/kds-lambda-consumer/index.js, source/lambda/msk-lambda-consumer/index.js, source/lambda/msk-lambda-kdf/index.js
- Git tree state: captured
- Evidence fingerprint: 81c65e967dd35cc25b929c584e279e929caa4e48d9dcb2344c800f07fa6ae301

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
