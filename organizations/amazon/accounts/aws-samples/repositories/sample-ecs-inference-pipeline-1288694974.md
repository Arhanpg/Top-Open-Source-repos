# aws-samples/sample-ecs-inference-pipeline

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ecs-inference-pipeline](https://github.com/aws-samples/sample-ecs-inference-pipeline)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ecs-inference-pipeline/blob/main/README.md)
- README blob SHA: 5b5bd278a9436a5b0ccce875af16d7dcaf8abf45
- README bytes captured: 31163
- README truncated at capture limit: False
- Repository ID: 1288694974
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:49:12+00:00

### Short excerpt (up to 300 words)

> **Intelligent routing** Router Lambda **Why asynchronous (SQS) instead AWS account with permissions All ECS tasks run

### README headings

- ECS GPU Inference Pipeline
- Architecture
- Request Flow
- Features
- Project Structure
- Prerequisites
- Deployment Walkthrough
- Step 1: Clone Repository and Set Variables
- Leave MODEL_S3_PATH empty to download from HuggingFace at runtime.
- Set to an S3 URI (e.g., s3://my-bucket/models/mistral-7b/) to load a pre-cached model.
- Step 2: Deploy Infrastructure with CloudFormation
- Expected: CREATE_COMPLETE
- Step 3: Retrieve Stack Outputs
- Step 4: Build and Push the Inference Container
- Package and upload the build source (buildspec.yml must be at the zip root)
- Trigger the build (pushes :latest and :v2.0.0 to ECR)
- Step 5: Deploy and Verify Both ECS Services
- Step 6: Test the Pipeline End-to-End
- → {"requestId": "550e8400-...", "tier": "small"}
- → {"requestId": "550e8400-...", "tier": "large"}
- Step 7: Observe GPU Auto-Repair
- List container instances and their health status
- Routing Logic
- CloudFormation Parameters
- GPU Auto-Repair
- GPU Metrics and Observability
- Infrastructure Provisioned (~70 resources)
- Request / Response Format
- Running Tests
- Key Design Decisions

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **Intelligent routing** Router Lambda

### Architecture and design: Key Design Decisions

> **Why asynchronous (SQS) instead

### Technology and requirements: Prerequisites

> AWS account with permissions

### Limitations and security: Security

> All ECS tasks run

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 210,533 |
| Shell | 2,533 |
| Dockerfile | 1,049 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- container/Dockerfile (capture: captured)
- tests/requirements.txt (capture: captured) — dependency clues: hypothesis, pytest, pyyaml

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 0
- Last updated: 2026-11-13T05:29:05Z
- Last pushed: 2026-11-16T07:30:16Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ecs-inference-pipeline)
- [README](https://github.com/aws-samples/sample-ecs-inference-pipeline/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ecs-inference-pipeline/issues)
- [Releases](https://github.com/aws-samples/sample-ecs-inference-pipeline/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
