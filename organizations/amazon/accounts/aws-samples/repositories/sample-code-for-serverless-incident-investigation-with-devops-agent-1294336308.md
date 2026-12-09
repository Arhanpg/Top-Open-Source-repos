# aws-samples/sample-code-for-serverless-incident-investigation-with-devops-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-code-for-serverless-incident-investigation-with-devops-agent](https://github.com/aws-samples/sample-code-for-serverless-incident-investigation-with-devops-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-code-for-serverless-incident-investigation-with-devops-agent/blob/main/README.md)
- README blob SHA: 40e5e12673c0b180d943b3c8bbed96697e4fef2a
- README bytes captured: 7070
- README truncated at capture limit: False
- Repository ID: 1294336308
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample serverless application with failure injection scenarios for demonstrating AWS DevOps Agent autonomous incident investigation capabilities

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:10:24+00:00

### Short excerpt (up to 300 words)

> graph LR A[API Gateway<br/>HTTP AWS Account with AWS See CONTRIBUTING for more

### README headings

- AWS DevOps Agent — Live Incident Investigation Demo
- Architecture
- Demo Scenarios
- Prerequisites
- Quick Start
- 1. Deploy the Application
- 2. Configure DevOps Agent
- Set your webhook URL and secret as environment variables
- Update the deployed Lambda
- 3. Verify Deployment
- Get API URL
- Health check
- Place a test order
- 4. Run a Demo Scenario
- Inject throttling (sets Lambda concurrency to 1)
- Send alert to DevOps Agent
- Watch the investigation in the DevOps Agent console!
- Reset when done
- Project Structure
- How It Works
- Alert Flow
- What DevOps Agent Investigates
- Dashboard
- Cleanup
- Cost
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> graph LR A[API Gateway<br/>HTTP

### Technology and requirements: Prerequisites

> AWS Account with AWS

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 50,036 |
| Shell | 17,421 |
| HTML | 14,293 |
| Dockerfile | 217 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: boto3, fastapi, httpx, hypothesis, pydantic, pytest, pytest-asyncio, uvicorn
- requirements.txt (capture: captured) — dependency clues: boto3, fastapi, mangum, pydantic, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-09-14T16:36:37Z
- Last pushed: 2026-10-22T14:26:10Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-code-for-serverless-incident-investigation-with-devops-agent)
- [README](https://github.com/aws-samples/sample-code-for-serverless-incident-investigation-with-devops-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-code-for-serverless-incident-investigation-with-devops-agent/issues)
- [Releases](https://github.com/aws-samples/sample-code-for-serverless-incident-investigation-with-devops-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
