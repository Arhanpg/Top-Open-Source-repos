# aws-samples/sample-genai-virtual-tryon

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-genai-virtual-tryon](https://github.com/aws-samples/sample-genai-virtual-tryon)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-genai-virtual-tryon/blob/main/README.md)
- README blob SHA: f90192aead3c2ed0b7d6ba5b88bcff074de75ed7
- README bytes captured: 6367
- README truncated at capture limit: False
- Repository ID: 1073138106
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T15:56:27+00:00

### Short excerpt (up to 300 words)

> **AI Virtual Try-On**: Amazon pip install -r requirements.txt **5 Lambda Functions**: Frontend, AWS CLI configured with See CONTRIBUTING for more

### README headings

- Virtual Try-On GenAI Application
- Features
- Architecture
- Components
- Quick Start
- Prerequisites
- 1. Deploy Infrastructure
- Clone repository
- Install dependencies and deploy
- Subsequent deployments
- 2. Setup Fashion Dataset
- Upload 60+ fashion items to S3
- Build searchable vector index
- Note: Run this command whenever you add/rename images or edit the csv so recommendations reflect the latest data. This will rebuild the index from what's in s3. Make sure to upload your new dataset to s3 before running this command.
- Replace "< YourDataIngestionFunctionName >" with the actual name of your Data Ingestion Function.
- 3. Access Application
- Get your web app URL from SAM output:
- WebAppUrl: https://{api-id}.execute-api.{region}.amazonaws.com/dev/
- How It Works
- User Journey
- Search Examples
- Sample Test Images
- Lambda Functions
- Analytics
- Project Structure
- Monitoring & Troubleshooting
- CloudWatch Logs
- Authors
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **AI Virtual Try-On**: Amazon

### Getting started and usage: Install dependencies and deploy

> pip install -r requirements.txt

### Architecture and design: Components

> **5 Lambda Functions**: Frontend,

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 143,851 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3, opensearch-py, pillow, requests, requests-aws4auth, toml

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 1
- Last updated: 2026-08-04T21:34:06Z
- Last pushed: 2026-03-26T02:36:17Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-genai-virtual-tryon)
- [README](https://github.com/aws-samples/sample-genai-virtual-tryon/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-genai-virtual-tryon/issues)
- [Releases](https://github.com/aws-samples/sample-genai-virtual-tryon/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
