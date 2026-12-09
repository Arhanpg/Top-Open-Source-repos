# aws-samples/sample-media-analysis-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-media-analysis-agent](https://github.com/aws-samples/sample-media-analysis-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-media-analysis-agent/blob/main/README.md)
- README blob SHA: 68b205f99e56535eb5738632c7336bf03a23c608
- README bytes captured: 35313
- README truncated at capture limit: False
- Repository ID: 1382390795
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample media analysis chat agent — detects objects and faces, transcribes meetings with speaker labels, extracts action items, and answers "where does this person appear?" from a reference photo. Built with Strands, Amazon Bedrock, Rekognition, Transcribe, Bedrock Data Automation, and ECS Fargate.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:21:39+00:00

### Short excerpt (up to 300 words)

> .ash/.ash.yaml suppresses the findings **Video analysis** — Upload Run the deployment from User (Browser) → CloudFront Install these before deployment: This project ships as

### README headings

- ProServe Discovery Agent
- Prerequisites
- Quick Start
- What It Does
- Architecture
- Configuration
- Infrastructure
- Deployment files
- Cloud Deployment (ECS Fargate + internal ALB + CloudFront + Cognito)
- Prerequisites
- Deploy
- Create the first user
- Managing Users
- List users
- Reset a user's password — preferred.
- Cognito issues a temporary password and forces the user to set their own at
- next sign-in, so no administrator ever knows the account password.
- Disable a user
- Managing the Service
- Stop (save cost — no running tasks)
- Restart
- Redeploy after code changes (rebuild image, push to ECR, then)
- Teardown / clean up
- Security Considerations for Production
- Already hardened in the reference deployment
- 1. Transport security beyond the default
- 2. Restrict the origin to your own distribution
- Find the service-managed group, then swap the ALB ingress rule to reference it
- 3. Network placement of the compute
- 4. AWS WAF and edge protection

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: ASH suppressions summary

> .ash/.ash.yaml suppresses the findings

### Features and capabilities: What It Does

> **Video analysis** — Upload

### Getting started and usage: Quick Start

> Run the deployment from

### Architecture and design: Architecture

> User (Browser) → CloudFront

### Technology and requirements: Prerequisites

> Install these before deployment:

### Limitations and security: Security Considerations for Production

> This project ships as

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 239,525 |
| Shell | 16,497 |
| Dockerfile | 2,317 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- requirements.txt (capture: captured) — dependency clues: aiohttp, bedrock-agentcore, boto3, botocore, cryptography, mcp, openpyxl, pandas, pillow, pydantic-settings, pyjwt, pymupdf, python-docx, python-multipart, qrcode, requests, soupsieve, starlette, strands-agents, strands-agents-builder

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-10-11T23:01:27Z
- Last pushed: 2026-09-22T22:04:09Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-media-analysis-agent)
- [README](https://github.com/aws-samples/sample-media-analysis-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-media-analysis-agent/issues)
- [Releases](https://github.com/aws-samples/sample-media-analysis-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
