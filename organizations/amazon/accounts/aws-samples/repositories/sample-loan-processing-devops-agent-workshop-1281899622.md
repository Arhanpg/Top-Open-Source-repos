# aws-samples/sample-loan-processing-devops-agent-workshop

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-loan-processing-devops-agent-workshop](https://github.com/aws-samples/sample-loan-processing-devops-agent-workshop)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-loan-processing-devops-agent-workshop/blob/main/README.md)
- README blob SHA: 08d784d1a9375785c1e9746e5aea7921ebaefd13
- README bytes captured: 19415
- README truncated at capture limit: False
- Repository ID: 1281899622
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

 Sample multi-service banking loan-processing app on AWS — ECS Fargate, RDS PostgreSQL, and ElastiCache Redis — used to demonstrate autonomous incident detection and investigation with AWS DevOps Agent.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:56:52+00:00

### Short excerpt (up to 300 words)

> flowchart TD U[Users] --> An AWS account with This sample uses simulated

### README headings

- Loan Management System — AWS DevOps Agent sample application
- Architecture
- Prerequisites
- Deploy
- 1. Build and push images, then deploy CDK
- Sign in to ECR
- Build all 10 service images
- Build the React frontend
- Deploy the CDK stack
- 2. Sync the frontend assets
- 3. Sign in with the demo credentials
- Loan processing flow
- Using the application outside the workshop
- DevOps Agent webhook configuration
- Local development
- Demo labs — AWS DevOps Agent
- Security
- Known limitations
- Static-analysis findings disclosed as accepted false positives
- Reporting security issues
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> flowchart TD U[Users] -->

### Technology and requirements: Prerequisites

> An AWS account with

### Limitations and security: Security

> This sample uses simulated

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 165,218 |
| TypeScript | 145,233 |
| Dockerfile | 15,185 |
| Shell | 6,740 |
| JavaScript | 973 |
| CSS | 837 |
| HTML | 390 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- frontend/Dockerfile (capture: captured)
- frontend/package.json (capture: captured) — dependency clues: @hookform/resolvers, @tanstack/react-query, @types/react, @types/react-dom, @vitejs/plugin-react, autoprefixer, axios, lucide-react, postcss, react, react-dom, react-hook-form, react-router-dom, tailwindcss, typescript, vite, zod
- infra/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, source-map-support, typescript
- services/audit-service/Dockerfile (capture: captured)
- services/audit-service/requirements.txt (capture: captured) — dependency clues: alembic, bcrypt, boto3, email-validator, fastapi, passlib, psycopg2-binary, pydantic, pydantic-settings, python-jose, python-multipart, redis, sqlalchemy, uvicorn
- services/auth-service/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-09-04T18:00:53Z
- Last pushed: 2026-10-22T17:49:23Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-loan-processing-devops-agent-workshop)
- [README](https://github.com/aws-samples/sample-loan-processing-devops-agent-workshop/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-loan-processing-devops-agent-workshop/issues)
- [Releases](https://github.com/aws-samples/sample-loan-processing-devops-agent-workshop/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
