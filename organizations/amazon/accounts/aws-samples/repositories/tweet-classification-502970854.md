# aws-samples/tweet-classification

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/tweet-classification](https://github.com/aws-samples/tweet-classification)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/tweet-classification/blob/main/README.md)
- README blob SHA: de524de1ef75887226f54c1f5444307f0c411396
- README bytes captured: 9055
- README truncated at capture limit: False
- Repository ID: 502970854
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Tweet classification for real-time alerts with Amazon SageMaker and Hugging Face

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-12T01:51:20+00:00

### Short excerpt (up to 300 words)

> Twitter provides endpoints that AWS CLI. Refer to See CONTRIBUTING for more

### README headings

- Tweet classification for real-time alerts with Amazon SageMaker and Hugging Face
- Deploy instructions
- Prerequisites
- Backend resources
- Twitter stream getter container
- 1. Create application
- 2. Create environment
- 3. Create service
- 4. Create secret to store the Twitter Bearer token
- 5. Edit service manifest
- 6. Add permission to write to the queue
- 7. Deploy service
- Rules examples for filtered stream
- (Optional) Alternative model deployment
- Clean up
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Rules examples for filtered stream

> Twitter provides endpoints that

### Technology and requirements: Prerequisites

> AWS CLI. Refer to

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Jupyter Notebook | 10,834 |
| Python | 8,634 |
| Dockerfile | 260 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- stream-getter/Dockerfile (capture: captured)
- stream-getter/requirements.txt (capture: captured) — dependency clues: backoff, boto3, botocore, requests
- backend/lambdas/queue_consumer/requirements.txt (capture: captured) — dependency clues: aws-lambda-powertools, boto3, botocore, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 10
- Forks at capture: 5
- Last updated: 2026-01-22T02:14:55Z
- Last pushed: 2024-05-21T01:41:11Z
- Topics: ecr, fargate, lambda, s3, sagemaker, sns, sqs

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/tweet-classification)
- [README](https://github.com/aws-samples/tweet-classification/blob/main/README.md)
- [Issues](https://github.com/aws-samples/tweet-classification/issues)
- [Releases](https://github.com/aws-samples/tweet-classification/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
