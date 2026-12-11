# aws-samples/stream-emr-on-eks

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/stream-emr-on-eks](https://github.com/aws-samples/stream-emr-on-eks)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/stream-emr-on-eks/blob/main/README.md)
- README blob SHA: 872947c3de0f5c1e403fbeaa23fa2afef3f2ec7a
- README bytes captured: 18137
- README truncated at capture limit: False
- Repository ID: 499759472
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T10:50:36+00:00

### Short excerpt (up to 300 words)

> Spark consumer applications reading Install the folowing tools:

### README headings

- Spark Structured Streaming Demo with EMR on EKS
- Spark examples - read stream from MSK
- Spark examples - read stream from Kinesis
- Deploy Infrastructure
- CloudFormation Deployment
- Customization
- create the bucket where customized code will reside
- Upload deployment assets to the S3 bucket
- CDK Deployment
- Prerequisites
- Deploy
- Post-deployment
- retrieve required environment variables
- create 2 Kafka topics
- list Kafka topic
- MSK integration
- 1. Submit a job with EMR on EKS
- Verify the job is running:
- can see the job pod in EKS
- verify in EMR console
- in Cloud9, run the consumer tool to check if any data comeing through in the target Kafka topic
- Cancel the long-running job (can get job id from the job submission output or in EMR console)
- 2. EMR on EKS with Fargate
- Verify the job is running on EKS Fargate
- verify in EMR console
- in Cloud9, run the consumer tool to check if any data comeing through in the target Kafka topic
- 3. (Optional) Submit step to EMR on EC2
- Verify
- verify in EMR console
- in Cloud9, run the consumer tool to check if any data comeing through in the target Kafka topic

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Spark examples - read stream from MSK

> Spark consumer applications reading

### Technology and requirements: Prerequisites

> Install the folowing tools:

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 54,978 |
| Shell | 18,595 |
| Jupyter Notebook | 9,697 |
| JavaScript | 5,592 |
| Dockerfile | 215 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- package.json (capture: captured) — dependency clues: aws-cdk
- requirements.txt (capture: captured)
- setup.py (capture: captured)
- source/package.json (capture: captured) — dependency clues: aws-cdk
- deployment/cdk-solution-helper/package.json (capture: captured) — dependency clues: aws-cdk, fs

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 9
- Forks at capture: 6
- Last updated: 2025-09-17T16:23:08Z
- Last pushed: 2026-07-28T09:43:59Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/stream-emr-on-eks)
- [README](https://github.com/aws-samples/stream-emr-on-eks/blob/main/README.md)
- [Issues](https://github.com/aws-samples/stream-emr-on-eks/issues)
- [Releases](https://github.com/aws-samples/stream-emr-on-eks/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
