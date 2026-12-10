# aws-samples/sample-paymentpro-devops-agent-workshop

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-paymentpro-devops-agent-workshop](https://github.com/aws-samples/sample-paymentpro-devops-agent-workshop)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-paymentpro-devops-agent-workshop/blob/main/README.md)
- README blob SHA: 0437f3f5b047f152d3fde83cb360c377785be0c3
- README bytes captured: 12251
- README truncated at capture limit: False
- Repository ID: 1274426864
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample multi-service payment processing app on AWS — ECS Fargate, Aurora PostgreSQL, and DynamoDB — used to demonstrate autonomous incident detection and investigation with AWS DevOps Agent.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:04:14+00:00

### Short excerpt (up to 300 words)

> PaymentPro is a sample ┌──────────────────────┐ │ CloudFront (CDN) Python 3.12+ Node.js 20+ See CONTRIBUTING.md for how

### README headings

- sample-paymentpro-devops-agent-workshop
- Overview
- Architecture
- Tech Stack
- Project Structure
- Quick Start
- Prerequisites
- Deploy
- Local development
- Start each in a separate terminal:
- ... and so on for routing/merchant/payment/analytics
- Frontend:
- Run tests
- Undeploy
- Features
- Payment processing
- Merchant portal
- Admin dashboard
- API Endpoints
- Fault Injection (DevOps Agent Demo)
- Use ambient AWS credentials (env vars or default profile),
- or set AWS_PROFILE=<your-profile> to target a specific profile.
- DevOps Agent Auto-Investigation
- Cost (AWS)
- Security
- Known limitations
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> PaymentPro is a sample

### Architecture and design: Architecture

> ┌──────────────────────┐ │ CloudFront (CDN)

### Technology and requirements: Prerequisites

> Python 3.12+ Node.js 20+

### Limitations and security: Security

> See CONTRIBUTING.md for how

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 287,052 |
| TypeScript | 67,009 |
| Shell | 37,329 |
| CSS | 6,194 |
| Dockerfile | 4,657 |
| HTML | 304 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- frontend/Dockerfile (capture: captured)
- frontend/package.json (capture: captured) — dependency clues: @types/react, @types/react-dom, @vitejs/plugin-react, react, react-dom, react-router-dom, typescript, vite
- infrastructure/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- shared/pyproject.toml (capture: captured) — dependency clues: mypy, pydantic, pytest, pytest-cov, ruff
- services/analytics/Dockerfile (capture: captured)
- services/analytics/pyproject.toml (capture: captured) — dependency clues: aiosqlite, asyncpg, fastapi, httpx, mypy, pydantic, pydantic-settings, pytest, pytest-asyncio, pytest-cov, ruff, sqlalchemy, structlog, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 2
- Last updated: 2026-09-07T10:40:36Z
- Last pushed: 2026-10-18T13:58:06Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-paymentpro-devops-agent-workshop)
- [README](https://github.com/aws-samples/sample-paymentpro-devops-agent-workshop/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-paymentpro-devops-agent-workshop/issues)
- [Releases](https://github.com/aws-samples/sample-paymentpro-devops-agent-workshop/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
