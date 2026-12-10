# aws-samples/sample-retail-sketch-to-3d

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-retail-sketch-to-3d](https://github.com/aws-samples/sample-retail-sketch-to-3d)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-retail-sketch-to-3d/blob/main/README.md)
- README blob SHA: 7ce5d2f655916ccabd5a1197b92877243dfa3452
- README bytes captured: 8098
- README truncated at capture limit: False
- Repository ID: 1265276666
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sketch-to-3D is an end-to-end Gen AI pipeline deployed on AWS transforming 2D sketches into photorealistic product images and interactive 3D models.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:21:13+00:00

### Short excerpt (up to 300 words)

> cd backend && python3 The Sketch-to-3D sample uses To deploy the sample

### README headings

- Product Conception: From Sketch to 3D
- Index
- Architecture
- Usage
- Prerequisites
- Deployment
- Install dependencies
- Create your config and set the deploy account + region.
- (setup_prerequisites resolves the account from STS automatically, but the
- other tools — cdk, sync_config — read these values from config.env.)
- then edit config.env to set AWS_ACCOUNT_ID and AWS_REGION accordingly
- Store HuggingFace token (both containers download gated weights at build/runtime)
- Provision S3 + Cognito + IAM
- Deploy all five CDK stacks (~10–15 min; bootstrap is scoped to your account/region)
- Build + deploy the two SageMaker endpoints (≈40–70 min each, can run in parallel)
- Deploy the frontend
- Tighten CORS now that the Amplify app exists
- Accessing the Application
- Cost
- Remove the Application
- Contributing
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install dependencies

> cd backend && python3

### Architecture and design: Architecture

> The Sketch-to-3D sample uses

### Technology and requirements: Prerequisites

> To deploy the sample

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 407,951 |
| JavaScript | 226,351 |
| CSS | 22,501 |
| Shell | 20,776 |
| Dockerfile | 12,860 |
| HTML | 361 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, boto3, constructs
- frontend/Dockerfile (capture: captured)
- frontend/package.json (capture: captured) — dependency clues: @aws-amplify/storage, @aws-amplify/ui-react, @google/model-viewer, @react-three/drei, @react-three/fiber, @vitejs/plugin-react, autoprefixer, aws-amplify, framer-motion, lucide-react, postcss, qrcode.react, react, react-dom, react-dropzone, react-router-dom, tailwindcss, three, vite
- backend/containers/sketch_to_image/Dockerfile (capture: captured)
- backend/containers/trellis/Dockerfile (capture: captured)
- backend/lambdas/capture_token/requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 1
- Last updated: 2026-09-08T19:14:20Z
- Last pushed: 2026-09-10T07:35:24Z
- Topics: 3d-modeling, aws-cdk, aws-samples, bedrock, retail, sagemaker, sketch-to-image, trellis

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-retail-sketch-to-3d)
- [README](https://github.com/aws-samples/sample-retail-sketch-to-3d/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-retail-sketch-to-3d/issues)
- [Releases](https://github.com/aws-samples/sample-retail-sketch-to-3d/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
