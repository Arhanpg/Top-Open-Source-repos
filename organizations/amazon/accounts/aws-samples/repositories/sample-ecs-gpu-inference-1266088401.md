# aws-samples/sample-ecs-gpu-inference

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ecs-gpu-inference](https://github.com/aws-samples/sample-ecs-gpu-inference)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ecs-gpu-inference/blob/main/README.md)
- README blob SHA: 6104d1cbf4d4460d54f8d0b4e40e4ba4684f39db
- README bytes captured: 14655
- README truncated at capture limit: False
- Repository ID: 1266088401
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample code for the AWS blog post "Run GPU batch inference on Amazon ECS Managed Instances with scale to zero".

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:48:48+00:00

### Short excerpt (up to 300 words)

> **How it works:** 1. AWS CLI v2 configured See CONTRIBUTING for more

### README headings

- GPU Batch Inference on Amazon ECS with Scale to Zero
- Architecture
- Prerequisites
- Deployment
- Step 1: Deploy the infrastructure
- Step 2: Build and push container images
- After the build succeeds, point the ECS task definition at the new images:
- Step 3: Submit an inference job
- Cold Start Breakdown
- Step 4: Retrieve the output
- Key Design Decisions
- Cost Considerations
- Customization
- Reproducible generation
- Cleanup
- 1. Empty and delete the S3 bucket (versioned, so all versions must be removed)
- 2. Delete all images from ECR (non-empty repositories block stack deletion)
- 3. Wait for scale-in to complete (no tasks running, no instances registered)
- 4. Delete the stack
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> **How it works:** 1.

### Technology and requirements: Prerequisites

> AWS CLI v2 configured

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 24,702 |
| Python | 16,216 |
| Dockerfile | 3,648 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- src/inference/Dockerfile (capture: captured)
- src/worker/Dockerfile (capture: captured)
- src/worker/requirements.txt (capture: captured) — dependency clues: boto3, python-json-logger, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-08-03T16:48:34Z
- Last pushed: 2026-08-03T16:47:29Z
- Topics: autoscaling, aws, ecs, gpu, inference, sqs

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ecs-gpu-inference)
- [README](https://github.com/aws-samples/sample-ecs-gpu-inference/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ecs-gpu-inference/issues)
- [Releases](https://github.com/aws-samples/sample-ecs-gpu-inference/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
