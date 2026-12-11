# aws-samples/sample-streaming-pipeline-kafka-flink-firehose-s3-cdk

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-streaming-pipeline-kafka-flink-firehose-s3-cdk](https://github.com/aws-samples/sample-streaming-pipeline-kafka-flink-firehose-s3-cdk)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-streaming-pipeline-kafka-flink-firehose-s3-cdk/blob/main/README.md)
- README blob SHA: b496041718928c03ec9a28dbbd84fa8c3a93aba5
- README bytes captured: 6947
- README truncated at capture limit: False
- Repository ID: 1009002467
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Real-time streaming pipeline using AWS CDK with Amazon MSK Serverless, Amazon Managed Flink, Amazon Kinesis Data Firehose, Amazon S3, and Amazon SageMaker Feature Store for stock market data processing.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:38:59+00:00

### Short excerpt (up to 300 words)

> This project demonstrates streaming **Feature Group**: Amazon SageMaker pip install -r requirements.txt This project demonstrates streaming pip install -r requirements.txt See CONTRIBUTING for more

### README headings

- Streaming Pipeline with Amazon MSK, Amazon Managed Flink, Amazon Kinesis Data Firehose & Amazon S3 - CDK
- Architecture Overview
- Quick Start
- 1. Environment Setup
- Clone the repository
- Create and activate Python virtual environment
- Install dependencies
- Install AWS CDK (if not already installed)
- 2. Configuration
- 3. Deploy Infrastructure
- Bootstrap CDK (first time only)
- Deploy all stacks
- Or deploy stacks individually
- 4. Deploy Flink Application
- Build and deploy Flink JAR to S3
- Stack Details
- MSKServerlessStack
- FlinkStack
- FirehoseToS3Stack
- SMFeatureStoreStack
- Data Flow Details
- Stock Data Structure
- Processing Pipeline
- Troubleshooting
- Common Issues
- Cleanup
- Destroy all stacks
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Architecture Overview

> This project demonstrates streaming

### Features and capabilities: SMFeatureStoreStack

> **Feature Group**: Amazon SageMaker

### Getting started and usage: Install dependencies

> pip install -r requirements.txt

### Architecture and design: Architecture Overview

> This project demonstrates streaming

### Technology and requirements: Install dependencies

> pip install -r requirements.txt

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 111,138 |
| Shell | 11,138 |
| Java | 10,275 |
| Batchfile | 437 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, aws-cdk.aws-kinesisanalytics-flink-alpha, aws-cdk.aws-lambda-python-alpha, aws-msk-iam-sasl-signer-python, cdk-nag, constructs, kafka-python
- flink-java-app/pom.xml (capture: captured) — dependency clues: aws-kinesisanalytics-runtime, aws-msk-iam-auth, flink-clients, flink-connector-base, flink-connector-kafka, flink-json, flink-runtime-web, flink-streaming-java, kafka-connectors, log4j-api, log4j-core, log4j-slf4j-impl, maven-compiler-plugin, maven-shade-plugin
- lambda/create_topic_lambda/requirements.txt (capture: captured)
- lambda_layer/kafka_layer/requirements.txt (capture: captured) — dependency clues: aws-msk-iam-sasl-signer-python, kafka-python

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 1
- Last updated: 2025-12-30T15:11:02Z
- Last pushed: 2026-04-13T18:34:38Z
- Topics: amazon-msk, aws-lambda, cdk, docker-compose, event-driven, flink, flink-examples, kinesis-firehose, msk, python, s3-bucket, sagemaker-feature-store, vscode

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-streaming-pipeline-kafka-flink-firehose-s3-cdk)
- [README](https://github.com/aws-samples/sample-streaming-pipeline-kafka-flink-firehose-s3-cdk/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-streaming-pipeline-kafka-flink-firehose-s3-cdk/issues)
- [Releases](https://github.com/aws-samples/sample-streaming-pipeline-kafka-flink-firehose-s3-cdk/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
