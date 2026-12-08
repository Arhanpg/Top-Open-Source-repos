# aws-samples/sample-aws-dapr-stateful-agents

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aws-dapr-stateful-agents](https://github.com/aws-samples/sample-aws-dapr-stateful-agents)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aws-dapr-stateful-agents/blob/main/README.md)
- README blob SHA: 76b67df76781b7004272f6173a68a91ca97c7cf5
- README bytes captured: 17232
- README truncated at capture limit: False
- Repository ID: 1177656593
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Multi-agent AI systems face challenges with state persistence, communication, and coordination when pods restart or fail. This pattern demonstrates how to build resilient, stateful AI agents using Dapr on Amazon EKS, using customer support ticket analysis as the example use case.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:31:11+00:00

### Short excerpt (up to 300 words)

> Dapr abstracts infrastructure complexity 4 specialized agents (Coordinator, AWS CLI configured (aws **Implemented:** ✅ Amazon Cognito

### README headings

- Dapr Stateful AI Agents on AWS
- Overview
- Key Features
- Architecture
- Event Flow
- Pipeline Flow
- Security
- Amazon Bedrock Security Considerations
- Encryption Notes
- AWS WAF Integration
- Shared Responsibility Model
- Quick Start
- Prerequisites
- Deploy
- Test
- Destroy
- Authentication
- Get credentials from CDK outputs
- Get JWT token
- Usage
- Submit a Ticket
- Example Response
- Async Processing
- Submit for async event-driven processing
- Testing
- Unit Tests
- Integration Tests
- Monitoring
- Agent logs
- Dapr sidecar logs

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> Dapr abstracts infrastructure complexity

### Features and capabilities: Key Features

> 4 specialized agents (Coordinator,

### Technology and requirements: Prerequisites

> AWS CLI configured (aws

### Limitations and security: Security

> **Implemented:** ✅ Amazon Cognito

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 142,479 |
| Shell | 58,122 |
| Dockerfile | 1,100 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agent/Dockerfile (capture: captured)
- agent/requirements.txt (capture: captured) — dependency clues: boto3, fastapi, httpx, pydantic, pydantic-settings, pytest, pytest-asyncio, pytest-cov, pytest-mock, python-json-logger, uvicorn
- cdk/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, boto3, constructs

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-03-13T14:16:56Z
- Last pushed: 2026-06-17T18:07:49Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aws-dapr-stateful-agents)
- [README](https://github.com/aws-samples/sample-aws-dapr-stateful-agents/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aws-dapr-stateful-agents/issues)
- [Releases](https://github.com/aws-samples/sample-aws-dapr-stateful-agents/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
