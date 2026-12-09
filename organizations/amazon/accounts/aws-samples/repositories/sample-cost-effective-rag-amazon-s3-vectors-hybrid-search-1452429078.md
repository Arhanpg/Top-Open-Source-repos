# aws-samples/sample-cost-effective-rag-amazon-s3-vectors-hybrid-search

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cost-effective-rag-amazon-s3-vectors-hybrid-search](https://github.com/aws-samples/sample-cost-effective-rag-amazon-s3-vectors-hybrid-search)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cost-effective-rag-amazon-s3-vectors-hybrid-search/blob/main/README.md)
- README blob SHA: 81eca27e1406466dd0f785d4ddbeb9c5af4e1aa2
- README bytes captured: 21236
- README truncated at capture limit: False
- Repository ID: 1452429078
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:38:24+00:00

### Short excerpt (up to 300 words)

> Drop documents into an python3 -m venv .venv Cost-effective retrieval augmented generation AWS account + credentials, See SECURITY.md for the

### README headings

- Build cost-effective RAG architectures using Amazon S3 Vectors with hybrid search
- What it does
- How it works
- Ingestion pipeline (per uploaded document)
- Query pipeline (per question)
- API reference
- POST /search - retrieval only
- POST /query - retrieval + grounded generation
- Project structure
- Prerequisites
- Quickstart
- run the test suite (no AWS needed)
- start the container runtime CDK bundles the Lambda asset with
- (Docker Desktop, `colima start`, or `finch vm start && export CDK_DOCKER=finch`)
- deploy (to your AWS CLI profile's Region; us-east-1 if none is set)
- verify the live deployment end to end (upload -> index -> search -> answer -> isolation)
- outputs from the deploy: ApiEndpoint, ApiKeyId, DocsBucketName, IngestionLogGroupName
- 1. ingest the sample runbook as tenant "anyexamplecompany"
- 2. raw retrieval - try mode dense vs sparse vs hybrid and compare rankings
- 3. grounded answer with citations
- 4. check the ingestion logs (look for document_ingested, document_deleted, document_rejected)
- 5. delete the document (its vectors and postings are removed too)
- Configuration (CDK context, `infra/cdk.json` or `-c key=value`)
- Cost estimate (us-east-1 list prices retrieved October 12, 2026)
- Notable design points
- Testing
- after deploying, end-to-end smoke test against the live stacks:
- Cleanup
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What it does

> Drop documents into an

### Getting started and usage: Quickstart

> python3 -m venv .venv

### Architecture and design: Build cost-effective RAG architectures using Amazon S3 Vectors with hybrid search

> Cost-effective retrieval augmented generation

### Technology and requirements: Prerequisites

> AWS account + credentials,

### Limitations and security: Security

> See SECURITY.md for the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 176,774 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infra/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- src/requirements.txt (capture: captured) — dependency clues: boto3, pypdf

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-10T11:45:37Z
- Last pushed: 2026-11-10T11:45:32Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cost-effective-rag-amazon-s3-vectors-hybrid-search)
- [README](https://github.com/aws-samples/sample-cost-effective-rag-amazon-s3-vectors-hybrid-search/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cost-effective-rag-amazon-s3-vectors-hybrid-search/issues)
- [Releases](https://github.com/aws-samples/sample-cost-effective-rag-amazon-s3-vectors-hybrid-search/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
