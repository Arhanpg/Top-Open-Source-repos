# aws-samples/aws-analytics-immersion-day

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-analytics-immersion-day](https://github.com/aws-samples/aws-analytics-immersion-day)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-analytics-immersion-day/blob/main/README.md)
- README blob SHA: 69df6e9fac8459947fafa7c1fc02e60f96e82bc2
- README bytes captured: 50794
- README truncated at capture limit: False
- Repository ID: 449492198
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Describes the concepts of lambda architecture and the actual deployment process with an example of building a serverless business intelligence systems using Amazon Kinesis, S3, Athena, OpenSearch Service, and QuickSight.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-30T01:32:14+00:00

### Short excerpt (up to 300 words)

> \[Top\] \[Top\] 1. Install AWS CDK See CONTRIBUTING for more

### README headings

- <a name="top"></a>AWS Analytics Immersion Day Workshop
- Table of Contents
- <a name="solutions-architecture-overview"></a>Solutions Architecture Overview
- <a name="preliminaries"></a>Lab setup
- <a name="kinesis-data-streams"></a>Create Kinesis Data Streams to receive input data
- <a name="kinesis-data-firehose"></a>Create Kinesis Data Firehose to store data in S3
- <a name="kinesis-data-pipeline"></a>Verify data pipeline operation
- <a name="athena"></a>Analyze data using Athena
- Step 1: Create a database
- Step 2: Create a table
- Step 3: Query Data
- <a name="amazon-quicksight-visualization"></a>Data visualization with QuickSight
- <a name="athena-ctas-lambda-function"></a>(Optional) Combine small files stored in S3 into large files using AWS Lambda Function
- Step 1: Create a table to store CTAS query results
- Step 2: Create an AWS Lambda Function
- <a name="amazon-es"></a>Create Amazon OpenSearch Service for Real-Time Data Analysis
- <a name="amazon-lambda-function"></a>Ingest real-time data into OpenSearch using AWS Lambda Functions
- To add a common library to Layers for use by Lambda functions,
- To create a Lambda function,
- <a name="create-firehose-role"></a>Enable the Lambda function to ingest records into Amazon OpenSearch
- <a name="amazon-es-kibana-visualization"></a>Data visualization with Kibana
- Recap and Review
- Resources
- Reference
- AWS Developer Guide By Services
- <a name="SSH-Tunnel-with-PuTTy-on-Windows"></a>SSH Tunnel for Kibana Instructions with PuTTy on Windows
- Further readings
- Amazon S3
- Amazon Athena
- Amazon Elasticsearch Service

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: <a name="solutions-architecture-overview"></a>Solutions Architecture Overview

> \[Top\]

### Architecture and design: <a name="solutions-architecture-overview"></a>Solutions Architecture Overview

> \[Top\]

### Technology and requirements: Prerequisites

> 1. Install AWS CDK

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 56,143 |
| Shell | 1,270 |
| Batchfile | 434 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- setup.py (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 15
- Forks at capture: 10
- Last updated: 2026-10-20T06:43:47Z
- Last pushed: 2026-07-28T15:51:14Z
- Topics: aws-athena, aws-elasticsearch, aws-kinesis, aws-kinesis-firehose, aws-kinesis-stream, aws-lambda, aws-quickstart, aws-s3

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-analytics-immersion-day)
- [README](https://github.com/aws-samples/aws-analytics-immersion-day/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-analytics-immersion-day/issues)
- [Releases](https://github.com/aws-samples/aws-analytics-immersion-day/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
