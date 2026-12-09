# aws-samples/sample-crawl4ai-bedrock-knowledge-base

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-crawl4ai-bedrock-knowledge-base](https://github.com/aws-samples/sample-crawl4ai-bedrock-knowledge-base)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-crawl4ai-bedrock-knowledge-base/blob/main/README.md)
- README blob SHA: c6a71dfdf4fd2ebb0f756c7c89343a1d8a7f125a
- README bytes captured: 17506
- README truncated at capture limit: False
- Repository ID: 1346546462
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Prepare web content with Crawl4AI and ingest it into Amazon Bedrock Knowledge Bases, with an optional scheduled AWS Fargate (CDK) deployment.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:40:24+00:00

### Short excerpt (up to 300 words)

> git clone https://github.com/aws-samples/sample-crawl4ai-bedrock-knowledge-base.git cd public websites through an One of the following IAM is least-privilege: S3

### README headings

- Prepare web content for Amazon Bedrock Knowledge Bases with Crawl4AI
- When to use this sample
- Architecture
- Prerequisites
- Quick Start
- 1. Clone and install
- 2. Configure (copy the example and fill in your values)
- edit config/pipeline.yaml: knowledge_base_id, data_source_id, s3_bucket, region, seed_urls
- 3. Run the full pipeline (crawl -> upload -> ingest, waits for completion)
- Running stages individually
- Running the tests
- Project structure
- Running it on AWS (optional)
- Configuration reference
- How metadata reaches retrieval
- Security
- Repeated runs and cleanup
- Troubleshooting
- Acknowledgments
- Contributing
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Clone and install

> git clone https://github.com/aws-samples/sample-crawl4ai-bedrock-knowledge-base.git cd

### Architecture and design: Architecture

> public websites through an

### Technology and requirements: Prerequisites

> One of the following

### Limitations and security: Security

> IAM is least-privilege: S3

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 100,566 |
| Dockerfile | 1,851 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: PyYAML, boto3, crawl4ai
- requirements.txt (capture: captured) — dependency clues: PyYAML, boto3, crawl4ai
- deploy/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, cdk-nag, constructs

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 6
- Forks at capture: 1
- Last updated: 2026-11-30T00:21:18Z
- Last pushed: 2026-10-13T20:03:12Z
- Topics: amazon-bedrock, aws-cdk, aws-fargate, crawl4ai, generative-ai, knowledge-bases, rag

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-crawl4ai-bedrock-knowledge-base)
- [README](https://github.com/aws-samples/sample-crawl4ai-bedrock-knowledge-base/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-crawl4ai-bedrock-knowledge-base/issues)
- [Releases](https://github.com/aws-samples/sample-crawl4ai-bedrock-knowledge-base/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
