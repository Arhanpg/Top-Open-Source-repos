# aws-samples/sample-s3-annotations-bedrock-enrichment

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-s3-annotations-bedrock-enrichment](https://github.com/aws-samples/sample-s3-annotations-bedrock-enrichment)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-s3-annotations-bedrock-enrichment/blob/main/README.md)
- README blob SHA: 52bfdddd07bd3a4012774586b35c9c9fa00119fe
- README bytes captured: 14177
- README truncated at capture limit: False
- Repository ID: 1416437302
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Event-driven AI enrichment for Amazon S3: AWS Lambda analyzes new documents with Amazon Bedrock and writes the results back as S3 annotations on the exact object version, with provenance, S3 Batch Operations backfill, and Athena queries over S3 Metadata annotation tables. AWS CDK (Python) sample.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:30:00+00:00

### Short excerpt (up to 300 words)

> pip install -r requirements.txt S3 Object Upload (documents/*.txt) An AWS account with **Annotation table refresh latency**:

### README headings

- S3 Annotations Bedrock Enrichment
- Architecture
- Prerequisites
- Quick Start
- 1. Install dependencies
- 2. Bootstrap your account/region for CDK (first time only)
- 3. Deploy all stacks
- 4. Upload the sample documents and wait for annotations
- 5. Verify the annotations on an object
- How It Works
- Verifying Results
- Backfilling Existing Objects
- Customization
- Cost Considerations
- Limitations
- Clean Up
- Security
- Lambda Dependencies
- Running the Tests
- Security Issue Notifications
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Install dependencies

> pip install -r requirements.txt

### Architecture and design: Architecture

> S3 Object Upload (documents/*.txt)

### Technology and requirements: Prerequisites

> An AWS account with

### Limitations and security: Limitations

> **Annotation table refresh latency**:

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 124,966 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, boto3, constructs
- lambda_functions/enrichment/requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-10-13T06:40:07Z
- Last pushed: 2026-10-13T06:34:34Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-s3-annotations-bedrock-enrichment)
- [README](https://github.com/aws-samples/sample-s3-annotations-bedrock-enrichment/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-s3-annotations-bedrock-enrichment/issues)
- [Releases](https://github.com/aws-samples/sample-s3-annotations-bedrock-enrichment/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
