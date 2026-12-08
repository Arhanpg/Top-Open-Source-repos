# aws-samples/sample-ai-security-posture-management

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ai-security-posture-management](https://github.com/aws-samples/sample-ai-security-posture-management)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ai-security-posture-management/blob/main/README.md)
- README blob SHA: 19201b46daf2eff13360780e6d8f40d7ea4f9bee
- README bytes captured: 25245
- README truncated at capture limit: False
- Repository ID: 1262045327
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AWS-native AI Security Posture Management for AI agents (Observe • Govern • Defend). Discovery, OWASP/NIST/MITRE posture rules, runtime detection   & Bedrock Guardrails enforcement, and AIDR integrations (Security Hub, GuardDuty) — open source, in-account, extensible.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T04:09:16+00:00

### Short excerpt (up to 300 words)

> Hotels, resorts, and convention AI SPM deploys as This is an extension, Discover, assess, and protect

### README headings

- AI Security Posture Management (AI SPM) on AWS
- Featured use case — Group Sales & Event Management with AI Planning (Hospitality)
- Architecture
- Prerequisites
- Repository layout
- Quick start
- 1. Run the backend locally
- Point at your platform (DynamoDB tables must exist, or use a local mock)
- Local development only: without Cognito the API rejects every request unless
- you opt out explicitly. spm.api.serve binds to 127.0.0.1 and refuses to start
- with auth off on any other address or inside ECS.
- Health check:
- 2. Run the dashboard locally
- 3. Deploy to AWS
- edit .env with your VPC, subnets, cluster, ALB, domain + ACM certificates,
- LiteLLM, etc.
- Users
- Configuration
- Govern rules
- Runtime detectors (Defend)
- Intent-based detection + build-to-runtime correlation
- Guardian — autonomous graduated response
- Deep Amazon Bedrock security
- Measure your defenses (red-team benchmark)
- AIDR integrations
- Extensibility
- Testing
- Security
- Cleanup
- The Cognito user pool is retained with deletion protection on. To remove it,

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Featured use case — Group Sales & Event Management with AI Planning (Hospitality)

> Hotels, resorts, and convention

### Architecture and design: Architecture

> AI SPM deploys as

### Technology and requirements: Prerequisites

> This is an extension,

### Limitations and security: AI Security Posture Management (AI SPM) on AWS

> Discover, assess, and protect

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 284,714 |
| TypeScript | 101,818 |
| Shell | 12,336 |
| Dockerfile | 1,028 |
| CSS | 441 |
| JavaScript | 184 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: boto3, diagrams, fastapi, garak, httpx, litellm, llm-guard, moto, opentelemetry-api, opentelemetry-exporter-otlp, opentelemetry-instrumentation-fastapi, opentelemetry-sdk, presidio-analyzer, presidio-anonymizer, pydantic, pytest, python-jose, temporalio, uvicorn
- requirements.txt (capture: captured) — dependency clues: boto3, fastapi, httpx, litellm, opentelemetry-api, opentelemetry-exporter-otlp, opentelemetry-instrumentation-fastapi, opentelemetry-sdk, pydantic, python-jose, temporalio, uvicorn
- spm-ui/Dockerfile (capture: captured)
- spm-ui/package.json (capture: captured) — dependency clues: @types/node, @types/react, @types/react-dom, amazon-cognito-identity-js, autoprefixer, next, postcss, react, react-dom, tailwindcss, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-10-30T00:48:51Z
- Last pushed: 2026-11-21T10:17:16Z
- Topics: agentic-ai, ai-agents, ai-security, ai-spm, aidr, aispm, amazon-bedrock, aws-security, bedrock-agentcore, genai-security, guardrails, litellm, llm-security, mcp, mitre-atlas, owasp-llm-top10, prompt-injection, shadow-ai

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ai-security-posture-management)
- [README](https://github.com/aws-samples/sample-ai-security-posture-management/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ai-security-posture-management/issues)
- [Releases](https://github.com/aws-samples/sample-ai-security-posture-management/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
