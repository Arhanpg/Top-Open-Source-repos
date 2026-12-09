# aws-samples/sample-intelligent-architecture-review

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-intelligent-architecture-review](https://github.com/aws-samples/sample-intelligent-architecture-review)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-intelligent-architecture-review/blob/main/README.md)
- README blob SHA: cd379fc8465109a72dfaae9ec0cdbbce7f0772a7
- README bytes captured: 17237
- README truncated at capture limit: False
- Repository ID: 1364518874
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AI-assisted review of system design documents against your organization's own architecture standards, for cloud and on-premises systems.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:58:28+00:00

### Short excerpt (up to 300 words)

> Organizations record their engineering **Prerequisites:** AWS credentials, Python **AI-assisted compliance review of See CONTRIBUTING for more

### README headings

- Architecture Compliance Review
- Overview
- Demo
- Features
- Rule library
- Validation
- Documents and search
- Administration
- Contents
- Additional documentation
- Quick start
- Backend → http://localhost:8000
- Frontend → http://localhost:3000
- Deploy to AWS
- 1. Create the deployment configuration (once per target).
- Set project_name and environment. Real tfvars files are gitignored.
- 2. Select and confirm the target account.
- 3. Deploy. ENVIRONMENT selects tfvars/<env>.tfvars (default: dev).
- 4. Create a user, then open the application.
- Architecture
- Observability and evaluation
- Testing
- Repo layout
- Tech stack
- Contributors
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> Organizations record their engineering

### Getting started and usage: Quick start

> **Prerequisites:** AWS credentials, Python

### Architecture and design: Architecture Compliance Review

> **AI-assisted compliance review of

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,478,190 |
| TypeScript | 969,324 |
| HCL | 199,789 |
| Shell | 41,148 |
| CSS | 9,671 |
| Dockerfile | 4,489 |
| JavaScript | 2,950 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/Dockerfile (capture: captured)
- backend/requirements.txt (capture: captured) — dependency clues: PyJWT, aws-opentelemetry-distro, boto3, fastapi, httpx, mangum, moto, opentelemetry-instrumentation-threading, pillow, pydantic, pydantic-settings, pymupdf, pytest, pytest-asyncio, pytest-cov, pytest-mock, python-dotenv, python-multipart, python-pptx, pyyaml
- frontend/package.json (capture: captured) — dependency clues: @base-ui/react, @tailwindcss/postcss, @testing-library/dom, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/node, @types/react, @types/react-dom, @vitest/coverage-v8, aws-amplify, class-variance-authority, clsx, eslint, eslint-config-next, jsdom, lucide-react, next, react, react-dom
- backend/services/pptx-converter/Dockerfile (capture: captured)
- backend/services/pptx-converter/requirements.txt (capture: captured) — dependency clues: PyMuPDF, fastapi, httpx, pydantic, starlette, uvicorn
- infrastructure/modules/knowledge-base/requirements.txt (capture: captured) — dependency clues: boto3, opensearch-py

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-11-19T23:46:19Z
- Last pushed: 2026-12-04T11:57:38Z
- Topics: amazon-bedrock, architecture-review, aws, compliance, fastapi, generative-ai, nextjs, on-premises, resilience, strands-agents, terraform

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-intelligent-architecture-review)
- [README](https://github.com/aws-samples/sample-intelligent-architecture-review/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-intelligent-architecture-review/issues)
- [Releases](https://github.com/aws-samples/sample-intelligent-architecture-review/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
