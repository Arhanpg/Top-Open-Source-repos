# aws-samples/comfyui-on-eks

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/comfyui-on-eks](https://github.com/aws-samples/comfyui-on-eks)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/comfyui-on-eks/blob/main/README.md)
- README blob SHA: 4ba0b82371f9b9efcc18555d01e2cc278eb35704
- README bytes captured: 30022
- README truncated at capture limit: False
- Repository ID: 736511023
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

ComfyUI on AWS

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T11:53:52+00:00

### Short excerpt (up to 300 words)

> 1. **Infrastructure as Code cd ~/comfyui-on-eks/auto_deploy/ && bash The solution's architecture is 1. Enable the desired 1. **Network Access Control**:

### README headings

- What's this
- Solution Features
- Security Considerations
- Solution Architecture
- Image Generation Demo
- Amazon Bedrock Integration
- Available Nodes
- Supported Models
- How Bedrock Access Works
- Prerequisites
- Example Workflows
- Deployment Instructions
- Prerequisites
- 1. Clone and prepare
- 2. Install dependencies
- 3. Deploy
- 4. Access
- 5. Delete all resources
- Model Management
- How Models Are Loaded
- Deployment Flow
- Included Models (~38 files, ~130 GB)
- Adding Custom Models
- The S3 models bucket (comfyui-models-<ACCOUNT>-<REGION>) is created automatically
- by the CDK deployment. Upload follows ComfyUI/models directory structure:
- The Lambda trigger automatically syncs to GPU nodes via SSM
- Or trigger a manual download via CodeBuild:
- Re-running Model Downloads
- On-Demand Model Downloads (Auto Model Downloader)
- Component Versions

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Solution Features

> 1. **Infrastructure as Code

### Getting started and usage: 2. Install dependencies

> cd ~/comfyui-on-eks/auto_deploy/ && bash

### Architecture and design: Solution Architecture

> The solution's architecture is

### Technology and requirements: Prerequisites

> 1. Enable the desired

### Limitations and security: Security Considerations

> 1. **Network Access Control**:

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 77,002 |
| Shell | 76,083 |
| JavaScript | 22,372 |
| TypeScript | 20,750 |
| Dockerfile | 3,780 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-quickstart/eks-blueprints, @types/node, aws-cdk, aws-cdk-lib, constructs, source-map-support, ts-node, typescript
- comfyui_image/Dockerfile (capture: captured)
- comfyui_image/custom_nodes/comfyui-bedrock/requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 167
- Forks at capture: 34
- Last updated: 2026-11-03T17:11:30Z
- Last pushed: 2026-11-12T18:45:20Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/comfyui-on-eks)
- [README](https://github.com/aws-samples/comfyui-on-eks/blob/main/README.md)
- [Issues](https://github.com/aws-samples/comfyui-on-eks/issues)
- [Releases](https://github.com/aws-samples/comfyui-on-eks/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
