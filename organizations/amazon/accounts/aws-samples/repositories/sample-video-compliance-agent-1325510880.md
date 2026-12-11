# aws-samples/sample-video-compliance-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-video-compliance-agent](https://github.com/aws-samples/sample-video-compliance-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-video-compliance-agent/blob/main/README.md)
- README blob SHA: 2e8aa2dbbc98cf8b621492667988292abe02ec0d
- README bytes captured: 19739
- README truncated at capture limit: False
- Repository ID: 1325510880
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:19:16+00:00

### Short excerpt (up to 300 words)

> Video Compliance Agent is **Generator Pipeline** 1. 📤 AWS CLI configured with Never commit .env or

### README headings

- 📖 Summary
- 🎬 Demo
- 🏗️ Architecture
- ⚡ Key Features
- 🚀 Quick Start
- Prerequisites
- First-Time Setup: Bootstrap
- Deploy
- Run
- The region you deployed to (us-east-1 unless overridden)
- Get bucket name from deployment output
- Upload video — triggers entire pipeline automatically.
- The video can live anywhere on your machine; only the s3://.../input/ destination matters.
- 📊 Capabilities
- 🎞️ Video Length & Throughput
- 🔀 Concurrency & Scale
- 🎯 Per-Shot Compliance Output
- 🏷️ Flag Categories
- 📁 Repository Structure
- 📦 Components
- Generator Stack (`VCPFargateStack`)
- Verifier Stack (`VCP-2-BackendStack`)
- ⚙️ Configuration
- Generator Trigger
- generator/vcp_2a/fargate_ecs.py
- Verifier Trigger
- Dual Mode Execution
- Manual mode — re-run verifier without re-running generator
- Change Model
- 🎛️ Hyperparameters

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: 📖 Summary

> Video Compliance Agent is

### Architecture and design: 🏗️ Architecture

> **Generator Pipeline** 1. 📤

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: 🔒 Security

> Never commit .env or

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 159,235 |
| TypeScript | 14,179 |
| Dockerfile | 5,732 |
| Shell | 4,665 |
| JavaScript | 363 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- generator/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- verifier/requirements.txt (capture: captured) — dependency clues: boto3, botocore, bs4, ffmpeg-python, imagehash, opencv-python, strands-agents
- verifier/backend/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, ts-jest, ts-node, typescript
- generator/vcp_2a/images/frame_selector/Dockerfile (capture: captured)
- generator/vcp_2a/images/frame_selector/requirements.txt (capture: captured) — dependency clues: ImageHash, boto3, botocore, opencv-python-headless, pillow, psutil
- generator/vcp_2a/images/image_analyzer/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-08-07T22:17:09Z
- Last pushed: 2026-10-31T08:36:17Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-video-compliance-agent)
- [README](https://github.com/aws-samples/sample-video-compliance-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-video-compliance-agent/issues)
- [Releases](https://github.com/aws-samples/sample-video-compliance-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
