# aws-samples/comfyui-personalized-generative-ai-avatars-app

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/comfyui-personalized-generative-ai-avatars-app](https://github.com/aws-samples/comfyui-personalized-generative-ai-avatars-app)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/comfyui-personalized-generative-ai-avatars-app/blob/main/README.md)
- README blob SHA: bb745d5486887c009ae65debcdf0c8ab7a195fab
- README bytes captured: 18865
- README truncated at capture limit: False
- Repository ID: 840232484
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T11:54:16+00:00

### Short excerpt (up to 300 words)

> wget -c https://huggingface.co/runwayml/stable-diffusion-v1-5/resolve/main/v1-5-pruned-emaonly.ckpt -O Before deploying this stack, This project implements several

### README headings

- ComfyUI on AWS with Optional Avatar App and Gallery
- Table of Contents
- Architecture Overview
- Services
- Deployment Types
- Prerequisites
- Getting Started
- Setting Up the Environment
- Building and Pushing Docker Images
- PRE-SYNC all required models that the Avatar App and Gallery can work.
- Deploying the Stack
- Accessing the Application
- Some Details on the deployed stack
- ComfyUI personalized avatar workflow
- Avatar App look and feel (it's a video)
- Avatar Gallery look and feel
- ComfyUI Admin Dashboard
- Uploading additional Models
- Cost Considerations
- Cleanup
- Security
- Authors
- Contributors
- License
- Acknowledgements
- Development Guidelines
- Related Projects

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: yum install wget

> wget -c https://huggingface.co/runwayml/stable-diffusion-v1-5/resolve/main/v1-5-pruned-emaonly.ckpt -O

### Technology and requirements: Prerequisites

> Before deploying this stack,

### Limitations and security: Security

> This project implements several

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 139,620 |
| Shell | 13,223 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- dockerfile (capture: captured)
- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, boto3, cdk-nag, constructs, requests, tqdm
- comfyui_avatar_app/dockerfile (capture: captured)
- comfyui_avatar_app/requirements.txt (capture: captured) — dependency clues: boto3, botocore, pillow, requests-toolbelt, streamlit, streamlit-cognito-auth
- comfyui_avatar_gallery/dockerfile (capture: captured)
- comfyui_avatar_gallery/requirements.txt (capture: captured) — dependency clues: boto3, botocore, streamlit, streamlit-autorefresh, streamlit-cognito-auth, streamlit-extras

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 63
- Forks at capture: 6
- Last updated: 2026-06-25T12:13:05Z
- Last pushed: 2026-02-20T13:13:22Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/comfyui-personalized-generative-ai-avatars-app)
- [README](https://github.com/aws-samples/comfyui-personalized-generative-ai-avatars-app/blob/main/README.md)
- [Issues](https://github.com/aws-samples/comfyui-personalized-generative-ai-avatars-app/issues)
- [Releases](https://github.com/aws-samples/comfyui-personalized-generative-ai-avatars-app/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
