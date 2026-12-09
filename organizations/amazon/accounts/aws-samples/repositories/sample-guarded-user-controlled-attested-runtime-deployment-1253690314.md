# aws-samples/sample-guarded-user-controlled-attested-runtime-deployment

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-guarded-user-controlled-attested-runtime-deployment](https://github.com/aws-samples/sample-guarded-user-controlled-attested-runtime-deployment)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-guarded-user-controlled-attested-runtime-deployment/blob/main/README.md)
- README blob SHA: 8c2d1806518531497c7e87cdef7317caf37c0cd8
- README bytes captured: 9835
- README truncated at capture limit: False
- Repository ID: 1253690314
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Secure LLM inference using AWS Nitro TPM attestation with Zero Operator Access. Deploy models in end user's accounts while protecting model weights.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:18:28+00:00

### Short excerpt (up to 300 words)

> **TPM-based Attestation**: Secure model cd ../ ./upload-models.sh AWS account with appropriate

### README headings

- Guardian Platform
- Code Base
- Prerequisites
- Infra Setup
- Model Builder Account (`MODEL_BUILDER_ACCOUNTID`)
- Model Consumer Account (`MODEL_CONSUMER_ACCOUNTID`)
- Getting Started
- 1. Configure Environment
- 2. Deploy Cross-Account Infrastructure
- ~300 seconds
- ~800 seconds
- Model Builder Account Setup
- 3. Download, Encrypt, and Upload the Model Weights
- Choose a different model if needed, but also update the --local-dir to match
- If not found: pip3 install huggingface_hub, or try ~/.local/bin/hf
- 4. Download AWS Nitro Root Certificate
- 5. Build the Container Images
- 6. Build the AMI
- 7. Update the KMS Policy with PCR Values
- 8. Share the AMI with the Model Consumer Account
- 9. Launch the Control Plane
- Model Consumer Account Setup
- 10. Configure DNS for the Control Plane
- 11. Launch the Consumer Instance
- Running Locally (Optional)
- Key Features
- Troubleshooting

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Key Features

> **TPM-based Attestation**: Secure model

### Getting started and usage: If not found: pip3 install huggingface_hub, or try ~/.local/bin/hf

> cd ../ ./upload-models.sh

### Technology and requirements: Prerequisites

> AWS account with appropriate

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 103,774 |
| TypeScript | 74,656 |
| Shell | 16,282 |
| Python | 4,798 |
| HTML | 3,405 |
| Dockerfile | 2,292 |
| CSS | 1,860 |
| JavaScript | 1,844 |
| Slim | 975 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infra/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, dotenv, jest, ts-jest, ts-node, typescript
- consumer/backend/Dockerfile (capture: captured)
- consumer/backend/go.mod (capture: captured) — dependency clues: github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/ec2, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/checksum, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/internal/s3shared, github.com/aws/aws-sdk-go-v2/service/kms, github.com/aws/aws-sdk-go-v2/service/s3, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts
- consumer/frontend/Dockerfile (capture: captured)
- consumer/frontend/package.json (capture: captured) — dependency clues: @cloudscape-design/components, @cloudscape-design/global-styles, @peculiar/x509, @testing-library/dom, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/jest, @types/node, @types/react, @types/react-dom, @types/react-router-dom, @xterm/addon-fit, @xterm/xterm, axios, node-forge, react, react-dom, react-router-dom, react-scripts
- controlplane/backend/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-06-15T19:43:03Z
- Last pushed: 2026-08-24T22:04:55Z
- Topics: aws, genai, iaac, zoa

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-guarded-user-controlled-attested-runtime-deployment)
- [README](https://github.com/aws-samples/sample-guarded-user-controlled-attested-runtime-deployment/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-guarded-user-controlled-attested-runtime-deployment/issues)
- [Releases](https://github.com/aws-samples/sample-guarded-user-controlled-attested-runtime-deployment/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
