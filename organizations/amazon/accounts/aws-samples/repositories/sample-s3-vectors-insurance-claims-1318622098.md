# aws-samples/sample-s3-vectors-insurance-claims

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-s3-vectors-insurance-claims](https://github.com/aws-samples/sample-s3-vectors-insurance-claims)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-s3-vectors-insurance-claims/blob/main/README.md)
- README blob SHA: 1308f357748ebde27581f3466030e9ccb0ccb17f
- README bytes captured: 22686
- README truncated at capture limit: False
- Repository ID: 1318622098
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:36:25+00:00

### Short excerpt (up to 300 words)

> Document Upload → S3 **Intelligent chunking** - documents An AWS account AWS S3 document bucket: Encrypted

### README headings

- Semantic Search with Amazon S3 Vectors and Amazon Bedrock
- Key Features
- Architecture
- Event Flow
- Component Summary
- Metadata pre-filtering
- AWS Services Used
- Prerequisites
- Getting Started
- 1. Clone the repository
- 2. Set up a Python virtual environment
- 3. Bootstrap AWS CDK (first time per account/region)
- 4. Deploy the infrastructure
- 5. Capture stack outputs
- 6. Verify the vector setup
- 7. Upload documents and images
- Upload sample claim documents (text)
- Upload sample damage photos (images - for multimodal search)
- Included: claim-photo-windshield-crack.png, claim-photo-side-panel-scratch.png,
- claim-photo-rear-bumper-dent.png, claim-photo-front-bumper-dent.png,
- claim-photo-hailstone-damage.png
- Or upload your own documents (supports .pdf, .txt, .md, .json, .jpg, .png)
- 8. Search your documents
- Text search against document index
- Scope a search to a single claim folder with a key prefix (metadata pre-filtering)
- Text search against image index (cross-modal: find images matching a description)
- Image-as-query search (find similar images by uploading a photo)
- Note: large images exceed shell argument limits, so we write to a temp file
- 9. (Optional) Batch-process existing documents
- 10. Run end-to-end tests

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Component Summary

> Document Upload → S3

### Features and capabilities: Key Features

> **Intelligent chunking** - documents

### Technology and requirements: Prerequisites

> An AWS account AWS

### Limitations and security: Security

> S3 document bucket: Encrypted

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 128,776 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- code/infrastructure/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- code/lambda/batch_processor/requirements.txt (capture: captured) — dependency clues: boto3
- code/lambda/delete_handler/requirements.txt (capture: captured) — dependency clues: boto3
- code/lambda/embedding_generator/requirements.txt (capture: captured) — dependency clues: boto3
- code/lambda/search_handler/requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-11-20T21:31:07Z
- Last pushed: 2026-10-29T22:21:37Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-s3-vectors-insurance-claims)
- [README](https://github.com/aws-samples/sample-s3-vectors-insurance-claims/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-s3-vectors-insurance-claims/issues)
- [Releases](https://github.com/aws-samples/sample-s3-vectors-insurance-claims/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
