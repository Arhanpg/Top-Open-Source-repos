# aws-samples/sample-trust-safety-orchestration-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-trust-safety-orchestration-agent](https://github.com/aws-samples/sample-trust-safety-orchestration-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-trust-safety-orchestration-agent/blob/main/README.md)
- README blob SHA: 30b436bc027071c7b17a9a62df0adb1f817cd709
- README bytes captured: 8361
- README truncated at capture limit: False
- Repository ID: 1294381545
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Autonomous Trust & Safety system using multi-agent orchestration on AWS. Detects, investigates, and enforces policy violations at scale with human-in-the-loop for sensitive cases. Built with Lambda, Step Functions, Bedrock, DynamoDB, and React.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:11:48+00:00

### Short excerpt (up to 300 words)

> ./setup.sh The system follows an AWS CLI v2 (configured See CONTRIBUTING for more

### README headings

- Trust & Safety Orchestration Agent
- Architecture
- AWS Services Used
- Prerequisites
- Quick Start
- Try the UI instantly (no AWS account needed)
- Deploy to AWS
- Option A: One command
- Option B: Step by step
- Step 1: Install dependencies and build
- Step 2: Deploy the backend
- Step 3: Seed demo data
- Step 4: Run the frontend locally (optional)
- Step 5: Deploy the frontend to S3 + CloudFront
- Makefile Commands
- Manual Deployment
- Backend
- Frontend
- Set VITE_API_URL and VITE_WS_URL from SAM deploy outputs
- Project Structure
- Cost Estimate
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Step 1: Install dependencies and build

> ./setup.sh

### Architecture and design: Architecture

> The system follows an

### Technology and requirements: Prerequisites

> AWS CLI v2 (configured

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 281,660 |
| TypeScript | 148,521 |
| HTML | 49,242 |
| JavaScript | 38,792 |
| Shell | 2,078 |
| Makefile | 1,269 |
| CSS | 127 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: boto3, moto, pydantic, pytest, pytest-cov, redis, ruff, ulid-py
- frontend/package.json (capture: captured) — dependency clues: @playwright/test, @testing-library/jest-dom, @testing-library/react, @types/react, @types/react-dom, @vitejs/plugin-react, autoprefixer, clsx, date-fns, eslint, jsdom, postcss, react, react-dom, react-router-dom, recharts, tailwindcss, typescript, vite, vitest
- lambdas/requirements.txt (capture: captured) — dependency clues: boto3, pydantic, redis, ulid-py

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-07-10T17:28:43Z
- Last pushed: 2026-10-23T12:58:36Z
- Topics: amazon-bedrock, aws-lambda, aws-step-functions, content-moderation, dynamodb, multi-agent, python, react, serverless, trust-safety

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-trust-safety-orchestration-agent)
- [README](https://github.com/aws-samples/sample-trust-safety-orchestration-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-trust-safety-orchestration-agent/issues)
- [Releases](https://github.com/aws-samples/sample-trust-safety-orchestration-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
