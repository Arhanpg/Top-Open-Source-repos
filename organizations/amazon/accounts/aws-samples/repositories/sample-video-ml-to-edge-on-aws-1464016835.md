# aws-samples/sample-video-ml-to-edge-on-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-video-ml-to-edge-on-aws](https://github.com/aws-samples/sample-video-ml-to-edge-on-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-video-ml-to-edge-on-aws/blob/main/README.md)
- README blob SHA: 41bd99ae50300a9617f8b9d00a9fcf8495d09d56
- README bytes captured: 32454
- README truncated at capture limit: False
- Repository ID: 1464016835
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample: collect labelled video clips from several sites, train a 3D CNN video classifier on Amazon SageMaker AI, approve it in the SageMaker Model Registry, and ship AWS KMS-signed ONNX releases to isolated edge gateways that verify before install. AWS CDK (TypeScript), synthetic dataset, non-production.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:20:28+00:00

### Short excerpt (up to 300 words)

> Everything deploys into one An AWS account, preferably Security is a shared

### README headings

- Video ML from contributed clips to signed edge releases on AWS
- Architecture
- How it works
- Repository layout
- Prerequisites
- Deploy
- Use
- 1. Download the dataset from this sample's GitHub release asset (dataset-v1) and
- verify it into data/conveyor (manifest.json plus <site>/<split>/<label>/*.mp4;
- train and val are contributed, test is held out). The script refuses an archive
- whose SHA-256 is not the one it pins. To use your own dataset, pass its archive
- URL and SHA-256.
- 2. Create one contributor per site. The script passes a one-time password to
- Cognito in a private temporary file and prints it once; sign in once at the
- portal with it to choose a new one.
- 3. Contribute the train and val clips with each contributor's new password
- (or upload single clips in the portal).
- 4. Train on a snapshot of the curated clips and the test split of data/conveyor
- (or the dataset directory passed as an argument). The script stops first if the
- account's Spot quota for ml.g4dn.xlarge training is 0, then follows the job; the
- registration function registers the model when the job completes, even if the
- script was stopped.
- 5. Find the newest model package and its test accuracy, then approve it; the
- release reaches every site within 15 minutes.
- 6. Open a site gateway's UI at http://localhost:8080 with the command in the
- stack's OpenUi output, and classify a clip from data/conveyor/<site>/test/.
- Cost
- Clean up
- Security
- Known limitations

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> Everything deploys into one

### Technology and requirements: Prerequisites

> An AWS account, preferably

### Limitations and security: Security

> Security is a shared

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 157,506 |
| TypeScript | 72,600 |
| JavaScript | 26,449 |
| CSS | 20,993 |
| Shell | 15,226 |
| HTML | 4,878 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- requirements.txt (capture: captured)
- infra/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, ts-jest, ts-node, typescript
- ml/train/requirements.txt (capture: captured) — dependency clues: flatbuffers, ml-dtypes, numpy, onnx, onnxruntime, opencv-python-headless, packaging, protobuf, typing-extensions

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-23T08:45:22Z
- Last pushed: 2026-11-19T16:05:12Z
- Topics: amazon-cognito, amazon-guardduty, amazon-sagemaker, aws, aws-cdk, aws-kms, aws-lambda, computer-vision, edge-ai, edge-computing, mlops, model-registry, model-signing, onnx, onnxruntime, pytorch, sagemaker, supply-chain-security, synthetic-data, video-classification

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-video-ml-to-edge-on-aws)
- [README](https://github.com/aws-samples/sample-video-ml-to-edge-on-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-video-ml-to-edge-on-aws/issues)
- [Releases](https://github.com/aws-samples/sample-video-ml-to-edge-on-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
