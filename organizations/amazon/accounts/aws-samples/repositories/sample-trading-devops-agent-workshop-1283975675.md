# aws-samples/sample-trading-devops-agent-workshop

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-trading-devops-agent-workshop](https://github.com/aws-samples/sample-trading-devops-agent-workshop)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-trading-devops-agent-workshop/blob/main/README.md)
- README blob SHA: d435376e6e7933df13197979f46b2823a7e5aa84
- README bytes captured: 13744
- README truncated at capture limit: False
- Repository ID: 1283975675
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample multi-service real-time trading platform on AWS — ECS Fargate, RDS PostgreSQL, ElastiCache Redis, and DynamoDB — used to demonstrate autonomous incident detection and investigation with AWS DevOps Agent.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:04:59+00:00

### Short excerpt (up to 300 words)

> +--------------+ +-------+------+ v +-----------+ An AWS account with See CONTRIBUTING for information

### README headings

- Trading Platform — AWS DevOps Agent sample application
- Architecture
- Prerequisites
- Deploy
- 1. Bootstrap and deploy the CDK stack
- Optional: configure DevOps Agent webhook integration
- Or deploy without the webhook (Lambda short-circuits at invocation):
- 2. Sync the frontend SPA
- 3. (Optional) Set up the GitHub Actions path for Lab 3
- Local development
- Demo labs
- Required Lab 1 — Bad deployment (`demo/lab1-bad-deployment/`)
- Required Lab 2 — Service endpoint misconfiguration (`demo/lab2-service-endpoint/`)
- Optional Lab 3 — GitHub Actions correlation (`demo/optional-github/`)
- Cleanup
- Estimated cost
- Security
- Known limitations
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> +--------------+ +-------+------+ v +-----------+

### Technology and requirements: Prerequisites

> An AWS account with

### Limitations and security: Security

> See CONTRIBUTING for information

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 183,474 |
| TypeScript | 59,866 |
| CSS | 13,208 |
| Dockerfile | 5,378 |
| Shell | 658 |
| HTML | 304 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- frontend/Dockerfile (capture: captured)
- frontend/package.json (capture: captured) — dependency clues: @types/react, @types/react-dom, @types/react-router-dom, @vitejs/plugin-react, lightweight-charts, react, react-dom, react-router-dom, typescript, vite
- infra/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- libs/common/pyproject.toml (capture: captured) — dependency clues: pydantic
- services/alert/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-09-18T19:52:30Z
- Last pushed: 2026-10-18T14:58:19Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-trading-devops-agent-workshop)
- [README](https://github.com/aws-samples/sample-trading-devops-agent-workshop/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-trading-devops-agent-workshop/issues)
- [Releases](https://github.com/aws-samples/sample-trading-devops-agent-workshop/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
