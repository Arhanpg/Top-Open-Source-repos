# aws-samples/sample-securing-ai-agents-with-auth0-on-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-securing-ai-agents-with-auth0-on-agentcore](https://github.com/aws-samples/sample-securing-ai-agents-with-auth0-on-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-securing-ai-agents-with-auth0-on-agentcore/blob/main/README.md)
- README blob SHA: fe8c3a68ba2086731fd2dfe495e25fe098e73406
- README bytes captured: 15040
- README truncated at capture limit: False
- Repository ID: 1299733881
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Securing AI Agents with Auth0 and Amazon Bedrock AgentCore — per-tier token isolation and RBAC

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:06:24+00:00

### Short excerpt (up to 300 words)

> The user logs in Python 3.10+ AWS account The Interceptor Lambda extracts

### README headings

- Securing AI Agents with Auth0 and AgentCore: Per-Tier Token Isolation and RBAC
- Architecture
- Architecture
- Token Flow (Sequence)
- How It Works
- Token Isolation
- RBAC (Role-Based Access Control)
- Security Headers (End-to-End Propagation)
- Step-by-Step Guide
- Prerequisites
- Step 1: Auth0 Setup
- 1.1 Create an API (Resource Server)
- 1.2 Set Default Audience (Optional)
- 1.3 Create Three Applications
- 1.4 Create Roles and Users
- 1.5 Create Auth0 Actions
- Step 2: Configure Environment
- Edit .env with your Auth0 domain, client IDs/secrets, and AWS credentials
- Step 3: Run the Notebook
- Connecting Your Production Auth0 Tenant (Coming from Cognito)
- Concept Mapping
- Code Changes
- URLs
- Cognito
- Auth0
- Token Requests
- Cognito: form-encoded + Basic auth
- Auth0: JSON body with audience
- Scope Format
- Cognito (prefixed with resource server identifier)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: How It Works

> The user logs in

### Technology and requirements: Prerequisites

> Python 3.10+ AWS account

### Limitations and security: Security Headers (End-to-End Propagation)

> The Interceptor Lambda extracts

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Jupyter Notebook | 67,794 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, httpx, mcp, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-04T16:40:36Z
- Last pushed: 2026-07-13T22:44:07Z
- Topics: agentcore, amazon-bedrock, auth0, aws-samples, mcp, oauth2, rbac, security

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-securing-ai-agents-with-auth0-on-agentcore)
- [README](https://github.com/aws-samples/sample-securing-ai-agents-with-auth0-on-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-securing-ai-agents-with-auth0-on-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-securing-ai-agents-with-auth0-on-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
