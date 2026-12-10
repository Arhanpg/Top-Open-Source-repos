# aws-samples/sample-serverless-ml-inference-pipeline

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-serverless-ml-inference-pipeline](https://github.com/aws-samples/sample-serverless-ml-inference-pipeline)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-serverless-ml-inference-pipeline/blob/main/README.md)
- README blob SHA: b67f989853965607757a5df76977d2ed126a1878
- README bytes captured: 17081
- README truncated at capture limit: False
- Repository ID: 1349701494
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:26:24+00:00

### Short excerpt (up to 300 words)

> pip install awscurl==0.39 awscurl Target technology stack: An AWS account, AWS **API auth is AWS_IAM

### README headings

- Stateful serverless ML inference with AWS Lambda and Amazon S3 Files
- 1. What this is (in plain terms)
- 2. Architecture
- 3. How it works
- 4. Repository layout
- 5. Prerequisites
- 6. Deploy (end to end)
- From the project root: /path/to/serverless-APG
- 6.1 Credentials + region (either `aws configure`, or export env vars)
- 6.2 Python environment for CDK + tooling (use python3.11/3.12 if available)
- 6.3 Make sure the container engine is running (Docker Desktop or Colima)
- 6.4 Bootstrap the account/Region once (creates the CDK asset bucket + roles)
- 6.5 Build the three sample models locally
- 6.6 Deploy the stack (bundles Lambda deps in Docker; approve the IAM prompt)
- 6.7 Upload the models into the bucket (name is in the stack Outputs)
- ...equivalent to, if you prefer the raw command:
- aws s3 cp models_local/ s3://<ModelBucketName>/models/ \
- --recursive --exclude "*" --include "*.onnx" --region us-east-1
- 7. Testing
- 7.1 Install awscurl (SigV4 signing)
- 7.2 Local unit tests (no AWS needed)
- 7.3 Confirm the models are in the bucket
- 7.4 Single-model inference — `POST /predict`
- 7.5 Prove the cross-invocation cache
- 7.6 Multi-model ensemble — `POST /ensemble`
- 7.7 Validation check (optional)
- 7.8 Inspect behind the scenes (optional)
- Recent ensemble workflow runs
- Tail a function's logs (find the name in the Lambda console / list-functions)
- Direct Lambda invoke (bypasses API Gateway / SigV4)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 7.1 Install awscurl (SigV4 signing)

> pip install awscurl==0.39 awscurl

### Architecture and design: 2. Architecture

> Target technology stack:

### Technology and requirements: 5. Prerequisites

> An AWS account, AWS

### Limitations and security: 9. Security

> **API auth is AWS_IAM

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 51,180 |
| Shell | 817 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- lambdas/combiner/requirements.txt (capture: captured) — dependency clues: aws-lambda-powertools, numpy
- lambdas/inference/requirements.txt (capture: captured) — dependency clues: aws-lambda-powertools, numpy, onnxruntime

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-09-01T12:38:11Z
- Last pushed: 2026-09-01T12:36:11Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-serverless-ml-inference-pipeline)
- [README](https://github.com/aws-samples/sample-serverless-ml-inference-pipeline/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-serverless-ml-inference-pipeline/issues)
- [Releases](https://github.com/aws-samples/sample-serverless-ml-inference-pipeline/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
