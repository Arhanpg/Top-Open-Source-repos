# aws-samples/sample-project-msk-msf-realtime-feature-pipeline-cdk

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-project-msk-msf-realtime-feature-pipeline-cdk](https://github.com/aws-samples/sample-project-msk-msf-realtime-feature-pipeline-cdk)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-project-msk-msf-realtime-feature-pipeline-cdk/blob/main/README.md)
- README blob SHA: b915ae1666b2d03f80d7ac2dfe957bef5a59afaf
- README bytes captured: 3810
- README truncated at capture limit: False
- Repository ID: 930204753
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Real-time Feature Pipeling using MSK, MSF and SageMaker FeatureStore

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:34:14+00:00

### Short excerpt (up to 300 words)

> This project implements a This project uses Apache The solution architecture consists Before proceeding with deployment

### README headings

- Sample Project of Real-time Feature Aggregation Pipeline
- 1. Overview
- 1.1 Cloud Architecture
- 1.2 Project Structure
- 2. Quick Setup
- 2.1 Pre-requirements
- 2.2 Build Flink Application
- 2.3 Deploy Infrastrcture
- 3. Run Demo
- 3.1 Demo Scenario
- 3.2 Generate and publish to simulate coupon issue log
- 3.3 Retrieve aggregated features
- 4. License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: 1. Overview

> This project implements a

### Features and capabilities: 3.3 Retrieve aggregated features

> This project uses Apache

### Architecture and design: 1.1 Cloud Architecture

> The solution architecture consists

### Technology and requirements: 2.1 Pre-requirements

> Before proceeding with deployment

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 67,114 |
| Jupyter Notebook | 30,546 |
| Python | 22,932 |
| Java | 9,376 |
| Shell | 829 |
| JavaScript | 157 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- packages/flink-feature-aggr-app/pom.xml (capture: captured) — dependency clues: aws-kinesisanalytics-runtime, aws-msk-iam-auth, flink-clients, flink-connector-base, flink-connector-kafka, flink-feature-aggr-app, flink-runtime-web, flink-streaming-java, flink-table-api-java-bridge, log4j-api, log4j-core, log4j-slf4j-impl, maven-compiler-plugin, maven-shade-plugin
- packages/infra/package.json (capture: captured) — dependency clues: @aws-cdk/aws-cognito-identitypool-alpha, @aws-cdk/aws-kinesisanalytics-flink-alpha, @aws-cdk/aws-lambda-python-alpha, @aws-cdk/aws-msk-alpha, @aws/pdk, @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-constants, cdk-iam-actions, cdk-nag, config, constructs, find-up, jest, ts-jest, ts-node, typescript
- packages/lambda/custom-resource/feature-group-create/requirements.txt (capture: captured) — dependency clues: cfnresponse, pandas, platformdirs, sagemaker, setuptools, urllib3
- packages/lambda/custom-resource/kafka-topic-create/requirements.txt (capture: captured) — dependency clues: aws-msk-iam-sasl-signer-python, cfnresponse, kafka-python, setuptools, urllib3
- packages/lambda/stream-pipeline/kafka-lambda-layer/requirements.txt (capture: captured) — dependency clues: aws-msk-iam-sasl-signer-python, kafka-python, setuptools
- packages/lambda/stream-pipeline/sagemaker-lambda-layer/requirements.txt (capture: captured) — dependency clues: platformdirs, sagemaker, urllib3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-09-16T11:01:17Z
- Last pushed: 2026-09-16T11:02:06Z
- Topics: feature-store, flink, kafka, msf, msk, streamming

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-project-msk-msf-realtime-feature-pipeline-cdk)
- [README](https://github.com/aws-samples/sample-project-msk-msf-realtime-feature-pipeline-cdk/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-project-msk-msf-realtime-feature-pipeline-cdk/issues)
- [Releases](https://github.com/aws-samples/sample-project-msk-msf-realtime-feature-pipeline-cdk/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
