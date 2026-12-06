# aws-samples/monitoring-apache-iceberg-table-metadata-layer

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/monitoring-apache-iceberg-table-metadata-layer](https://github.com/aws-samples/monitoring-apache-iceberg-table-metadata-layer)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/monitoring-apache-iceberg-table-metadata-layer/blob/main/README.md)
- README blob SHA: 91215bf3562cf26c92c5113713f21aae5b188c74
- README bytes captured: 10315
- README truncated at capture limit: False
- Repository ID: 788116267
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample code to collect Apache Iceberg metrics for table monitoring

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T22:41:43+00:00

### Short excerpt (up to 300 words)

> This solution uses Docker PyIceberg is a Python See CONTRIBUTING for more

### README headings

- Monitoring Apache Iceberg Table metadata layer using AWS Lambda, AWS Glue and AWS CloudWatch
- Table of Contents
- Solution Tenets
- Technical implementation
- Metrics collected
- Setup
- Prerequisites
- Install Docker
- Install SAM CLI
- Configuring IAM permissions for AWS Glue
- Build and Deploy
- 1. Build AWS Lambda using AWS SAM CLI
- 2. Deploy AWS Lambda using AWS SAM CLI
- Parameters
- 3. Configure EventBridge Trigger
- Initialize a boto3 client
- Parameters
- glue_table_names = ["<<REPLACE TABLE 1>>", "<<REPLACE TABLE 1>>"]
- Create EventBridge Rule
- Add Lambda as a target to the EventBridge Rule
- 4. (Optional) Create CloudWatch Dashboard
- Data to fill in the template
- Path to cloudwatch template file
- Test Locally
- Dependencies
- Clean Up
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install Docker

> This solution uses Docker

### Technology and requirements: Dependencies

> PyIceberg is a Python

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 14,521 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- lambda/requirements.txt (capture: captured) — dependency clues: boto3, botocore, pandas, pyiceberg, typing_extensions

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 29
- Forks at capture: 9
- Last updated: 2025-11-06T20:13:55Z
- Last pushed: 2024-08-18T09:15:53Z
- Topics: apache-iceberg, apache-spark, aws, aws-cloudwatch, aws-glue, aws-lambda, data-quality, monitoring, pyiceberg, sam-cli

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/monitoring-apache-iceberg-table-metadata-layer)
- [README](https://github.com/aws-samples/monitoring-apache-iceberg-table-metadata-layer/blob/main/README.md)
- [Issues](https://github.com/aws-samples/monitoring-apache-iceberg-table-metadata-layer/issues)
- [Releases](https://github.com/aws-samples/monitoring-apache-iceberg-table-metadata-layer/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
