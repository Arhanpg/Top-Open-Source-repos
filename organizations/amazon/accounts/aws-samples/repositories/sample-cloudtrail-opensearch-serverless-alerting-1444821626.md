# aws-samples/sample-cloudtrail-opensearch-serverless-alerting

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cloudtrail-opensearch-serverless-alerting](https://github.com/aws-samples/sample-cloudtrail-opensearch-serverless-alerting)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cloudtrail-opensearch-serverless-alerting/blob/main/README.md)
- README blob SHA: 0cfb86f4310f13df6ed44d3b298e2c0cf3908a28
- README bytes captured: 8975
- README truncated at capture limit: False
- Repository ID: 1444821626
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

 Sample for CloudTrail log analytics and alerting: OpenSearch Ingestion streams CloudTrail logs from S3 into a private OpenSearch Serverless collection, and an hourly Fargate task runs a PPL query and sends SNS alerts.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:53:36+00:00

### Short excerpt (up to 300 words)

> An AWS account and See CONTRIBUTING for more

### README headings

- CloudTrail log analytics and alerting with Amazon OpenSearch Serverless
- Repository layout
- Prerequisites
- Deploy
- Test the detection task
- Query with PPL
- Uses out() and NET from the previous section.
- Create events by service and API call
- 20 most recent Create events and who made them
- Create events in the last 24 hours, grouped by caller
- Monitor ingestion
- Clean up
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> An AWS account and

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 4,387 |
| Dockerfile | 687 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cloudtrail-alert/Dockerfile (capture: captured)
- cloudtrail-alert/requirements.txt (capture: captured) — dependency clues: boto3, botocore, certifi, charset-normalizer, idna, jmespath, python-dateutil, requests, requests-aws4auth, s3transfer, six, urllib3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-17T20:10:15Z
- Last pushed: 2026-11-10T20:19:41Z
- Topics: cloudtrail, cloudtrail-events, cloudtrail-logs, log, log-analysis, logging, opensearch

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cloudtrail-opensearch-serverless-alerting)
- [README](https://github.com/aws-samples/sample-cloudtrail-opensearch-serverless-alerting/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cloudtrail-opensearch-serverless-alerting/issues)
- [Releases](https://github.com/aws-samples/sample-cloudtrail-opensearch-serverless-alerting/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
