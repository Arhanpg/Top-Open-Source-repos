# aws-samples/spark-on-aws-lambda

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/spark-on-aws-lambda](https://github.com/aws-samples/spark-on-aws-lambda)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/spark-on-aws-lambda/blob/main/README.md)
- README blob SHA: 88b53fcd9487451fa8d7a57640e3d2f59a36a34b
- README bytes captured: 20979
- README truncated at capture limit: False
- Repository ID: 597145730
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Spark runtime on AWS Lambda

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T10:39:47+00:00

### Short excerpt (up to 300 words)

> Apache Spark on AWS The Spark on AWS

### README headings

- Please refer the Wikipage for latest updates. https://github.com/aws-samples/spark-on-aws-lambda/wiki
- Introduction
- Architecture
- Current Challenge
- AWS Lambda Memory to CPU Mapping
- Initialization Duration on AWS Lambda
- DockerFile
- sparkLambdaHandler.py
- spark-class
- libs/glue_functions-AWS Glue and PySpark Integration
- Key functionalities of the script include:
- libs/soal_read_write_lib.py - Large File processing using AWS Lambda
- libs/split-large-file-to-smaller-chunks.sh
- spark-scripts
- sample-spark-script-csv-to-hudi-table.py
- sample-spark-script-csv-to-iceberg-table.py
- sample-spark-script-csv-to-delta-table.py
- sample-accomodations-to-deequ.py
- sample_script_glue_integration
- download_jar.sh
- <ins>VPC, Roles and Execution</ins>
- <p><u>High level steps to build AWS Lambda using Spark container</u></p>
- Build, test, and deploy containers to the Amazon ECR repository.
- Run the docker
- Create the Amazon ECR repository using command line
- Amazon ECR push to repository
- Required Permission pushing image in Amazon ECR
- <p><u>AWS Lambda task creation</u></p>
- Required Permission for creating AWS Lambda function
- <p><u>AWS Lambda function execution</u></p>

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Apache Spark on AWS

### Architecture and design: Architecture

> The Spark on AWS

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 54,149 |
| Shell | 14,346 |
| Dockerfile | 3,517 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- requirements.txt (capture: captured) — dependency clues: boto3, matplotlib, numpy, openpyxl, pandas, s3fs, scikit-learn, seaborn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 114
- Forks at capture: 38
- Last updated: 2026-09-15T04:32:22Z
- Last pushed: 2025-08-28T16:47:42Z
- Topics: aws, aws-lambda, docker, serverless

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/spark-on-aws-lambda)
- [README](https://github.com/aws-samples/spark-on-aws-lambda/blob/main/README.md)
- [Issues](https://github.com/aws-samples/spark-on-aws-lambda/issues)
- [Releases](https://github.com/aws-samples/spark-on-aws-lambda/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
