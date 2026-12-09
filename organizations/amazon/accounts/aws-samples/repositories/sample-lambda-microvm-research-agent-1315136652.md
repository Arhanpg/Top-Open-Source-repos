# aws-samples/sample-lambda-microvm-research-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-lambda-microvm-research-agent](https://github.com/aws-samples/sample-lambda-microvm-research-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-lambda-microvm-research-agent/blob/main/README.md)
- README blob SHA: 371f069a4b2b4c74a9f5c0abbdbb689868f76889
- README bytes captured: 19970
- README truncated at capture limit: False
- Repository ID: 1315136652
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:39:15+00:00

### Short excerpt (up to 300 words)

> See the numbered Request **AWS CLI v2.28+** (required **Cognito authentication**: All API

### README headings

- Research Agent on AWS Lambda MicroVMs
- Architecture
- Request Flow (numbered in diagram)
- Prerequisites
- Verify your AWS CLI version
- macOS
- Linux
- API Gateway CloudWatch Logs (one-time account setup)
- Create the role
- Attach the managed logging policy
- Wait for IAM propagation, then set it on the account
- Project Structure
- Deployment
- Step 1: Deploy Backend Infrastructure
- Step 2: Add Web Search Target (one-time)
- Step 3: Package and Build MicroVM Image
- Step 4: Launch the MicroVM
- Step 5: Build the boto3 Lambda Layer
- Step 6: Deploy Frontend Infrastructure
- Step 7: Get Stack Outputs
- Step 8: Create a User
- Step 9: Configure and Run the UI
- Step 10: Build for Production
- Deploy dist/ to S3 + CloudFront, Amplify Hosting, or any static host
- Set VITE_* env vars in your CI/CD pipeline
- API
- POST /research (async submit)
- GET /tasks/{taskId} (poll for result)
- How It Works
- Session-Based Research

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: How It Works

> See the numbered Request

### Technology and requirements: Prerequisites

> **AWS CLI v2.28+** (required

### Limitations and security: Security

> **Cognito authentication**: All API

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 24,694 |
| TypeScript | 16,728 |
| Shell | 13,574 |
| CSS | 7,072 |
| Dockerfile | 639 |
| HTML | 301 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- research-agent-ui/package.json (capture: captured) — dependency clues: @aws-amplify/auth, @types/react, @types/react-dom, @vitejs/plugin-react, amazon-cognito-identity-js, aws-amplify, react, react-dom, react-markdown, remark-gfm, typescript, vite
- research-agent/Dockerfile (capture: captured)
- research-agent/requirements.txt (capture: captured) — dependency clues: beautifulsoup4, boto3, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-09-11T03:24:36Z
- Last pushed: 2026-11-03T01:42:23Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-lambda-microvm-research-agent)
- [README](https://github.com/aws-samples/sample-lambda-microvm-research-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-lambda-microvm-research-agent/issues)
- [Releases](https://github.com/aws-samples/sample-lambda-microvm-research-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
