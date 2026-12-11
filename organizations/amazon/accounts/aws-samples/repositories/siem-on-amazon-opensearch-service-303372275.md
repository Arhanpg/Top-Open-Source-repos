# aws-samples/siem-on-amazon-opensearch-service

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/siem-on-amazon-opensearch-service](https://github.com/aws-samples/siem-on-amazon-opensearch-service)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/siem-on-amazon-opensearch-service/blob/main/README.md)
- README blob SHA: a537ec39f6463af9c7bf1dd35bcae0e8dce7977d
- README bytes captured: 22728
- README truncated at capture limit: False
- Repository ID: 303372275
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A solution for collecting, correlating and visualizing multiple types of logs to help investigate security incidents.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T10:25:47+00:00

### Short excerpt (up to 300 words)

> In this tutorial, you See CONTRIBUTING for more

### README headings

- SIEM on Amazon OpenSearch Service
- Architecture
- Supported Log Types
- Contribution
- Dashboard
- Getting Started
- 1. Quick Start
- 2. Configuring OpenSearch Dashboards
- 3. Loading logs into OpenSearch Service
- Workshop
- Updating SIEM
- Upgrading the OpenSearch Service domain
- Checking es-loader Layer (Configuration File) Version
- Updating the CloudFormation stack
- Changing Configurations
- Changing the OpenSearch Service domain resources after deployment
- Managing the index and customizing SIEM
- Near-real-time logs loading from non-SIEM-managed S3 buckets
- Loading stored logs through batch processing
- Throttling of es-loader in an emergency
- AWS resources created by the CloudFormation template
- Cleanup
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Getting Started

> In this tutorial, you

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 712,028 |
| Shell | 33,821 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- source/cdk-deployment-samples/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib
- source/cdk/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, boto3
- source/lambda/add_pandas_layer/requirements.txt (capture: captured) — dependency clues: crhelper
- source/lambda/deploy_es/requirements.txt (capture: captured) — dependency clues: boto3, botocore, crhelper, opensearch-py, requests, urllib3
- source/lambda/es_loader/requirements.txt (capture: captured) — dependency clues: attrs, aws-lambda-powertools, boto3, botocore, geoip2, opensearch-py, requests, ua-parser, urllib3, xmltodict
- source/lambda/es_loader_stopper/requirements.txt (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 673
- Forks at capture: 208
- Last updated: 2026-11-19T22:00:26Z
- Last pushed: 2026-08-18T04:39:50Z
- Topics: aws, security

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/siem-on-amazon-opensearch-service)
- [README](https://github.com/aws-samples/siem-on-amazon-opensearch-service/blob/main/README.md)
- [Issues](https://github.com/aws-samples/siem-on-amazon-opensearch-service/issues)
- [Releases](https://github.com/aws-samples/siem-on-amazon-opensearch-service/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
