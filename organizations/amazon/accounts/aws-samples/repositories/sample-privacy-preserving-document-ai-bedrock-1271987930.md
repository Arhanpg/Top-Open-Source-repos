# aws-samples/sample-privacy-preserving-document-ai-bedrock

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-privacy-preserving-document-ai-bedrock](https://github.com/aws-samples/sample-privacy-preserving-document-ai-bedrock)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-privacy-preserving-document-ai-bedrock/blob/main/README.md)
- README blob SHA: 64793dae437b0c004aa6a35c475a7544524d3a70
- README bytes captured: 15805
- README truncated at capture limit: False
- Repository ID: 1271987930
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:29:02+00:00

### Short excerpt (up to 300 words)

> PDF ─▶ [2] OCR 1. **AWS account** with The pipeline aborts Stage

### README headings

- Privacy-Preserving Document AI with Amazon Bedrock
- How it works
- Repository layout
- Prerequisites
- Provision infrastructure (optional, CDK)
- Run locally
- 1. Make sure your vLLM endpoint and AWS credentials are available.
- 2. Start all three services (ocr-service, pii-service, orchestrator).
- 3. Run a sample document through the pipeline — either already-OCR'd text...
- ...or a PDF, which also exercises Stage 2:
- Run the services without Docker
- API
- Configuration
- Tests
- Deploy to AWS
- ECS Fargate (CDK)
- Kubernetes (plain manifests)
- Build and push the three images yourself first (e.g. to ECR), then:
- GPU OCR (optional)
- Adding another language
- Regenerating the sample PDFs
- Extending this sample
- Cleanup
- If you ran `cdk deploy` (ECS Fargate path):
- If you ran `kubectl apply -k` (Kubernetes path):
- Security notes
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: How it works

> PDF ─▶ [2] OCR

### Technology and requirements: Prerequisites

> 1. **AWS account** with

### Limitations and security: Security notes

> The pipeline aborts Stage

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 94,258 |
| TypeScript | 14,353 |
| JavaScript | 4,040 |
| Dockerfile | 2,816 |
| Shell | 1,545 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- deploy/cdk/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, ts-node, typescript
- deploy/ocr-gpu/Dockerfile (capture: captured)
- src/ocr-service/Dockerfile (capture: captured)
- src/ocr-service/requirements.txt (capture: captured) — dependency clues: fastapi, httpx, numpy, paddleocr, paddlepaddle, pdf2image, python-multipart, uvicorn
- src/orchestrator/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 2
- Last updated: 2026-08-15T06:24:03Z
- Last pushed: 2026-08-15T06:23:54Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-privacy-preserving-document-ai-bedrock)
- [README](https://github.com/aws-samples/sample-privacy-preserving-document-ai-bedrock/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-privacy-preserving-document-ai-bedrock/issues)
- [Releases](https://github.com/aws-samples/sample-privacy-preserving-document-ai-bedrock/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
