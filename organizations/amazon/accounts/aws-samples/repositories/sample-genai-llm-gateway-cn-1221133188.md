# aws-samples/sample-genai-llm-gateway-cn

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-genai-llm-gateway-cn](https://github.com/aws-samples/sample-genai-llm-gateway-cn)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-genai-llm-gateway-cn/blob/main/README.md)
- README blob SHA: 26b9e7ca7d37e49395d007e1039405318a59ea2f
- README bytes captured: 11694
- README truncated at capture limit: False
- Repository ID: 1221133188
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T15:51:16+00:00

### Short excerpt (up to 300 words)

> This project provides a **Network Isolation** — VPC 1. Client applications access Terraform ≥ 1.5 AWS aws ec2 authorize-security-group-ingress \

### README headings

- Guidance for Multi-Provider Generative AI Gateway on AWS
- Table of Contents
- Project Overview
- China Region Support
- What's Different in China
- China-Specific Changes in This Fork
- Quick Start (China Region)
- 1. Clone and configure
- Edit .env — set your region, credentials, etc.
- 2. Mirror container images (run from a machine that can reach ghcr.io)
- 3. Deploy
- 4. Add your IP to ALB security group
- Architecture
- Architecture Steps
- AWS Services Used
- Distribution Options
- Scenario 1: Direct ALB Access (Recommended for China)
- Scenario 2: Public with CloudFront (Global Regions)
- Scenario 3: Custom Domain with Route 53
- Scenario 4: Private VPC Only
- Configuration Reference
- Security
- ALB Access Control
- Allow specific IPs only
- After deployment, add IPs via CLI
- Security Features
- CloudFront Authentication (Global Only)
- How to Deploy
- Prerequisites
- Step-by-Step

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Project Overview

> This project provides a

### Features and capabilities: Security Features

> **Network Isolation** — VPC

### Architecture and design: Architecture Steps

> 1. Client applications access

### Technology and requirements: Prerequisites

> Terraform ≥ 1.5 AWS

### Limitations and security: 4. Add your IP to ALB security group

> aws ec2 authorize-security-group-ingress \

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 186,276 |
| Python | 144,383 |
| Shell | 47,553 |
| Dockerfile | 2,281 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- middleware/Dockerfile (capture: captured)
- middleware/requirements.txt (capture: captured) — dependency clues: anyio, boto3, botocore, cryptography, fastapi, google-crc32c, httpx, okta-jwt-verifier, openai, psycopg2-binary, pydantic, sqlalchemy, uvicorn
- scripts/requirements.txt (capture: captured) — dependency clues: litellm, python-dotenv, tabulate, termcolor
- tests/requirements.txt (capture: captured) — dependency clues: aiohttp, boto3, locust, openai, pytest, pytest-asyncio, python-dotenv, requests
- litellm-fake-llm-load-testing-server-terraform/docker/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 43
- Forks at capture: 13
- Last updated: 2026-08-11T15:52:06Z
- Last pushed: 2026-10-06T17:55:59Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-genai-llm-gateway-cn)
- [README](https://github.com/aws-samples/sample-genai-llm-gateway-cn/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-genai-llm-gateway-cn/issues)
- [Releases](https://github.com/aws-samples/sample-genai-llm-gateway-cn/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
