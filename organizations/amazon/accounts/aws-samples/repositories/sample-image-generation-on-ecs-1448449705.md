# aws-samples/sample-image-generation-on-ecs

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-image-generation-on-ecs](https://github.com/aws-samples/sample-image-generation-on-ecs)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-image-generation-on-ecs/blob/main/README.md)
- README blob SHA: d17042c4c48bb1b3d6b286db462db7dc1adc8d16
- README bytes captured: 21229
- README truncated at capture limit: False
- Repository ID: 1448449705
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Run Z-Image-Turbo, a 6B-parameter diffusion transformer, on Amazon ECS with AWS Inferentia2 and GPU. Includes AWS CDK stacks, a Step Functions and AWS Batch compile pipeline with EFS caching, per-resolution ECS services behind an internal ALB, and a React web app.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:46:27+00:00

### Short excerpt (up to 300 words)

> git clone https://github.com/aws-samples/sample-image-generation-on-ecs.git && ECS on EC2 (not AWS account with the See CONTRIBUTING for more

### README headings

- Image Generation on Amazon ECS with AWS Inferentia2
- Architecture
- Request Flow
- Key Design Decisions
- Quick Start
- Prerequisites
- Deploy
- 1. Clone and install
- 2. Configure environment (3 values drive everything)
- Edit .env:
- CDK_DEFAULT_ACCOUNT=123456789012
- CDK_DEFAULT_REGION=us-east-1
- ZIMAGE_ENV=dev
- 3. Bootstrap (deploys platform + cicd stacks)
- 4. Deploy inference first (web depends on the inference ALB)
- Wait for pipeline to complete (~25-45 min on first deploy)
- 5. Deploy web (requires inference stack to be deployed)
- 6. Create an admin user
- 7. Get the web app URL (CloudFront), then open it and sign in
- Using the API
- Get a token
- Generate an image
- Infrastructure
- CI/CD Pipelines
- Inference Pipeline (6 stages)
- Web Pipeline (3 stages)
- Directory Structure
- Model Compilation
- Configuration
- Environment (.env)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Clone and install

> git clone https://github.com/aws-samples/sample-image-generation-on-ecs.git &&

### Architecture and design: Key Design Decisions

> ECS on EC2 (not

### Technology and requirements: Prerequisites

> AWS account with the

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 781,816 |
| TypeScript | 105,972 |
| Makefile | 25,985 |
| Shell | 8,978 |
| CSS | 1,713 |
| HTML | 1,161 |
| JavaScript | 1,034 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- package.json (capture: captured) — dependency clues: aws-cdk
- pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, aws-lambda-powertools, boto3, cdk-nag, constructs, loguru, pydantic, pydantic-settings, pyyaml
- runtime/requirements.txt (capture: captured) — dependency clues: diffusers, huggingface_hub, loguru, transformers
- web/backend/requirements.txt (capture: captured) — dependency clues: aioboto3, boto3, fastapi, loguru, mangum, pillow, pydantic, pydantic-settings, python-jose, python-multipart, uvicorn, websockets
- web/frontend/package.json (capture: captured) — dependency clues: @tanstack/react-query, @types/react, @types/react-dom, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitejs/plugin-react, autoprefixer, axios, clsx, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, lucide-react, postcss, react, react-dom, react-router-dom, recharts, tailwind-merge, tailwindcss

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-11-18T16:23:20Z
- Last pushed: 2026-11-24T09:24:37Z
- Topics: aws, aws-batch, aws-cdk, aws-neuron, cdk, diffusion-model, ecs, generative-ai, inferentia-2, neuron, step-functions, text-to-image

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-image-generation-on-ecs)
- [README](https://github.com/aws-samples/sample-image-generation-on-ecs/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-image-generation-on-ecs/issues)
- [Releases](https://github.com/aws-samples/sample-image-generation-on-ecs/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
