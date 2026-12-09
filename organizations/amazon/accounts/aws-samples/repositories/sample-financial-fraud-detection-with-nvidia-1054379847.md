# aws-samples/sample-financial-fraud-detection-with-nvidia

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-financial-fraud-detection-with-nvidia](https://github.com/aws-samples/sample-financial-fraud-detection-with-nvidia)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-financial-fraud-detection-with-nvidia/blob/main/README.md)
- README blob SHA: e91bf0afa60fccc4e0f86b66dd5d94d78a666dbf
- README bytes captured: 13515
- README truncated at capture limit: False
- Repository ID: 1054379847
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T15:12:03+00:00

### Short excerpt (up to 300 words)

> You'll need an AWS Install dependencies: make install See CONTRIBUTING for reporting

### README headings

- GNN based financial fraud detection on AWS with Nvidia
- The Pipeline
- Getting Started
- Prerequisites
- Deployment (Multi-Stage)
- Check Triton image build
- Check training image build
- Check preprocessing image build
- See notebooks/extra/download.md for download instructions
- Run 'make info' to find your actual bucket name
- Option A: Use Makefile (recommended - handles model registration)
- Option B: Deploy via CDK (uses fixed model path)
- Verification
- Quick Reference
- Setup
- Infrastructure
- Pipeline
- Model & Deployment
- Image Building
- Testing
- Utilities
- Understanding the Workflow
- Troubleshooting
- What's Next
- Cleanup
- Delete endpoint first
- Then destroy stacks
- Or destroy all at once (may require multiple runs if dependencies fail)
- Contributing
- Security

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Getting Started

> You'll need an AWS

### Technology and requirements: Prerequisites

> Install dependencies: make install

### Limitations and security: Security

> See CONTRIBUTING for reporting

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Jupyter Notebook | 569,111 |
| Python | 138,022 |
| TypeScript | 37,133 |
| Makefile | 11,095 |
| Dockerfile | 4,335 |
| Shell | 3,663 |
| JavaScript | 157 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: boto3, botocore, category-encoders, ipykernel, jupyter, matplotlib, numpy, pandas, scikit-learn, seaborn, tritonclient
- infra/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, ts-jest, ts-node, typescript
- notebooks/requirements.txt (capture: captured) — dependency clues: boto3, botocore, category_encoders, grpcio, matplotlib, numpy, pandas, scikit-learn, seaborn, tritonclient
- triton/Dockerfile (capture: captured)
- workflows/pyproject.toml (capture: captured) — dependency clues: boto3, category-encoders, numpy, pandas, pipdeptree, pyarrow, sagemaker, scikit-learn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 17
- Forks at capture: 5
- Last updated: 2026-12-04T14:00:30Z
- Last pushed: 2026-10-08T09:52:22Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-financial-fraud-detection-with-nvidia)
- [README](https://github.com/aws-samples/sample-financial-fraud-detection-with-nvidia/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-financial-fraud-detection-with-nvidia/issues)
- [Releases](https://github.com/aws-samples/sample-financial-fraud-detection-with-nvidia/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
