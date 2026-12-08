# aws-samples/sample-AIDevops-Prometheus-MCP

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-AIDevops-Prometheus-MCP](https://github.com/aws-samples/sample-AIDevops-Prometheus-MCP)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-AIDevops-Prometheus-MCP/blob/main/README.md)
- README blob SHA: 3997eb11500167513190465b85705fbb6d071f4f
- README bytes captured: 19704
- README truncated at capture limit: False
- Repository ID: 1104572440
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T04:15:52+00:00

### Short excerpt (up to 300 words)

> ┌─────────────────┐ ┌─────────────────────────────────────────────────────────┐ │ MCP npm install ┌─────────────────┐ ┌─────────────────────────────────────────────────────────┐ │ MCP npm install See SECURITY.md for security

### README headings

- Prometheus MCP Lambda Server - CDK Deployment
- 🏗️ **Architecture Overview**
- 🏗️ **CDK Deployment Architecture**
- 🚀 **Quick Deploy**
- Option 1: Local Deployment (with AWS Profile)
- 1. Install dependencies
- 2. Set AWS profile (replace with your values)
- 3. Bootstrap CDK (first time only) - specify region explicitly
- 4. Deploy all stacks - ALWAYS use --region flag to avoid conflicts
- 5. Update config with client secret (use same profile)
- 6. Test deployment
- 7. Test MCP endpoint (optional - requires authentication)
- Option 2: AWS CloudShell Deployment (No Profile Needed)
- 1. Open AWS CloudShell from AWS Console
- 2. Clone/upload project to CloudShell
- (Upload via Actions > Upload file or use git clone)
- 3. Install dependencies
- 4. Bootstrap CDK (first time only)
- 5. Deploy all stacks
- 6. Update config with client secret (CloudShell version)
- 7. Test deployment
- 8. Download mcp-server-config.json via Actions > Download file
- 📋 **Prerequisites**
- 🔧 **Step-by-Step Deployment**
- 1. AWS Profile Configuration
- Configure a new AWS profile (recommended)
- Enter your AWS Access Key ID, Secret, Region, and output format
- Or use existing profile
- Verify profile works
- 2. Setup Environment

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: 🏗️ **Architecture Overview**

> ┌─────────────────┐ ┌─────────────────────────────────────────────────────────┐ │ MCP

### Getting started and usage: 1. Install dependencies

> npm install

### Architecture and design: 🏗️ **Architecture Overview**

> ┌─────────────────┐ ┌─────────────────────────────────────────────────────────┐ │ MCP

### Technology and requirements: 1. Install dependencies

> npm install

### Limitations and security: 🔒 **Security**

> See SECURITY.md for security

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 12,687,035 |
| C | 87,450 |
| TypeScript | 13,165 |
| Shell | 7,843 |
| JavaScript | 4,986 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, typescript
- lambda/requirements.txt (capture: captured) — dependency clues: PyJWT, cryptography
- lambda-mcp-wrapper/lambda/pyproject.toml (capture: captured) — dependency clues: boto3, httpx, loguru, mcp, pydantic, python-dotenv, requests
- lambda-mcp-wrapper/lambda/requirements.txt (capture: captured) — dependency clues: boto3, loguru, mcp, pydantic, python-dotenv, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 1
- Last updated: 2026-06-25T06:59:58Z
- Last pushed: 2026-03-28T12:00:58Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-AIDevops-Prometheus-MCP)
- [README](https://github.com/aws-samples/sample-AIDevops-Prometheus-MCP/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-AIDevops-Prometheus-MCP/issues)
- [Releases](https://github.com/aws-samples/sample-AIDevops-Prometheus-MCP/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
