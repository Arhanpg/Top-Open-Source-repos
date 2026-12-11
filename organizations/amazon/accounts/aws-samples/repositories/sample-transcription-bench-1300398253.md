# aws-samples/sample-transcription-bench

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-transcription-bench](https://github.com/aws-samples/sample-transcription-bench)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-transcription-bench/blob/main/README.md)
- README blob SHA: 88b3a87f420be8bf8a7755d08fb8ffcb16516043
- README bytes captured: 16184
- README truncated at capture limit: False
- Repository ID: 1300398253
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:06:12+00:00

### Short excerpt (up to 300 words)

> Upload audio (WAV, up git clone <repository-url> cd End-to-end flow: the React **Infrastructure**: AWS CDK (TypeScript)

### README headings

- TranscribeBench
- Features
- Architecture
- Project Structure
- Tech Stack
- Prerequisites
- SageMaker GPU instance quotas
- Quick Start
- Useful flags
- Tear Down
- Useful flags
- Configuration Reference
- `.deploy-config` keys
- Stack outputs
- Manual Deployment
- 1. Set CDK env vars
- 2. Upload SageMaker BYOC artifacts (optional; skip if you don't need
- the Whisper or Qwen ASR endpoints). This step downloads both models'
- weights from HuggingFace on your workstation, packages each with its
- inference handler, and uploads model.tar.gz files to S3.
- 3. Deploy the backend
- 4. Populate frontend/.env.production from the stack outputs above
- 5. Build and push the frontend
- Sign In
- Troubleshooting
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> Upload audio (WAV, up

### Getting started and usage: Quick Start

> git clone <repository-url> cd

### Architecture and design: Architecture

> End-to-end flow: the React

### Technology and requirements: Tech Stack

> **Infrastructure**: AWS CDK (TypeScript)

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 339,711 |
| Shell | 41,321 |
| Python | 16,746 |
| CSS | 7,197 |
| HTML | 1,161 |
| JavaScript | 558 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-sdk/client-apigatewaymanagementapi, @aws-sdk/client-bedrock-runtime, @aws-sdk/client-dynamodb, @aws-sdk/client-lambda, @aws-sdk/client-s3, @aws-sdk/client-sagemaker-runtime, @aws-sdk/client-transcribe, @aws-sdk/lib-dynamodb, @aws-sdk/s3-request-presigner, @types/aws-lambda, @types/jest, @types/node, @types/uuid, aws-cdk, aws-cdk-lib, constructs, esbuild, fast-check, jest, ts-jest
- frontend/package.json (capture: captured) — dependency clues: @types/diff-match-patch, @types/react, @types/react-dom, @vitejs/plugin-react, aws-amplify, diff-match-patch, html2canvas-pro, jspdf, react, react-dom, react-router-dom, typescript, vite, vitest
- backend/workers/sagemaker/nvidia-parakeet/requirements.txt (capture: captured) — dependency clues: librosa, nemo_toolkit, soundfile, torch
- backend/workers/sagemaker/qwen-asr/requirements.txt (capture: captured) — dependency clues: qwen-asr, soundfile
- backend/workers/sagemaker/whisper-large-v3/requirements.txt (capture: captured) — dependency clues: accelerate, soundfile, transformers

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-10-05T14:02:34Z
- Last pushed: 2026-10-18T14:41:56Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-transcription-bench)
- [README](https://github.com/aws-samples/sample-transcription-bench/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-transcription-bench/issues)
- [Releases](https://github.com/aws-samples/sample-transcription-bench/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
