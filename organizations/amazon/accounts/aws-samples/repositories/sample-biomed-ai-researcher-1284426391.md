# aws-samples/sample-biomed-ai-researcher

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-biomed-ai-researcher](https://github.com/aws-samples/sample-biomed-ai-researcher)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-biomed-ai-researcher/blob/main/README.md)
- README blob SHA: 802f2d44ba2fb10a0ec14acc1c12d99b32e64fc9
- README bytes captured: 8970
- README truncated at capture limit: False
- Repository ID: 1284426391
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T20:59:37+00:00

### Short excerpt (up to 300 words)

> After biomarker extraction, two The pipeline is orchestrated AWS account with access See CONTRIBUTING for reporting

### README headings

- Generative AI Pipeline for Biomedical Literature Analysis
- Architecture
- Pipeline Flow
- 1. Authentication & Upload
- 2. Event-Driven Trigger
- 3. PDF Extraction & Indexing (BDA Sub-Step Function)
- 4. Relevance Filtering
- 5. Biomarker Extraction
- 6. Parallel Analysis (Summary + Outcomes)
- 7. Results & Frontend Access
- AWS Services Used
- Prerequisites
- Deployment
- 1. Deploy the infrastructure
- 2. Generate frontend configuration
- 3. Build and run the frontend
- One-step deployment
- Configuration
- Prompt Templates
- CDK Configuration
- Project Structure
- Cleanup
- Security
- Disclaimer
- Authors
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: 6. Parallel Analysis (Summary + Outcomes)

> After biomarker extraction, two

### Architecture and design: Architecture

> The pipeline is orchestrated

### Technology and requirements: Prerequisites

> AWS account with access

### Limitations and security: Security

> See CONTRIBUTING for reporting

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 212,338 |
| Python | 96,277 |
| CSS | 5,288 |
| JavaScript | 2,862 |
| Shell | 1,897 |
| HTML | 546 |
| Batchfile | 377 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: Pillow, beautifulsoup4, boto3, cryptography, mypy-boto3-bedrock-runtime, pypdfium2, tenacity
- cdk/package.json (capture: captured) — dependency clues: @aws-solutions-constructs/aws-eventbridge-lambda, @types/jest, @types/node, aws-cdk, aws-cdk-lib, aws-solutions-constructs, cdk-nag, constructs, jest, ts-jest, ts-node, typescript
- front-end/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock, @aws-sdk/client-bedrock-runtime, @eslint/js, @phosphor-icons/react, @radix-ui/react-accordion, @radix-ui/react-checkbox, @radix-ui/react-dialog, @radix-ui/react-hover-card, @radix-ui/react-label, @radix-ui/react-popover, @radix-ui/react-progress, @radix-ui/react-radio-group, @radix-ui/react-select, @radix-ui/react-slot, @radix-ui/react-switch, @radix-ui/react-tabs, @radix-ui/react-toast, @tailwindcss/container-queries, @types/node, @types/react
- cdk/lib/constructs/pdf_chunk/lambdas/s3_reader/requirements.txt (capture: captured) — dependency clues: aws-lambda-powertools, boto3, botocore, opensearch-py, requests, requests-aws4auth
- cdk/lib/constructs/pdf_chunk/layers/boto3/requirements.txt (capture: captured) — dependency clues: aws-lambda-powertools, aws-xray-sdk, boto3, botocore
- cdk/lib/constructs/pdf_chunk/layers/opensearch/requirements.txt (capture: captured) — dependency clues: opensearch-py

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-10-01T20:18:12Z
- Last pushed: 2026-12-05T02:26:24Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-biomed-ai-researcher)
- [README](https://github.com/aws-samples/sample-biomed-ai-researcher/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-biomed-ai-researcher/issues)
- [Releases](https://github.com/aws-samples/sample-biomed-ai-researcher/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
