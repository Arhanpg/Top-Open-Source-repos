# aws-samples/sample-for-kiro-self-service-with-feishu

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-for-kiro-self-service-with-feishu](https://github.com/aws-samples/sample-for-kiro-self-service-with-feishu)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-for-kiro-self-service-with-feishu/blob/main/README.md)
- README blob SHA: db128e2e7ec7cfa4141908b08a7d2a325baeae74
- README bytes captured: 9282
- README truncated at capture limit: False
- Repository ID: 1495759613
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-20T21:27:51+00:00

### Short excerpt (up to 300 words)

> Design choices: **No long-term An AWS account with See CONTRIBUTING for more

### README headings

- Self-service Kiro credit pool accounts with Feishu
- Architecture
- Screenshots
- Prerequisites
- Deploy
- 1. DynamoDB tables
- 2. Store the service configuration as an SSM SecureString (never in user data)
- 3. Launch Amazon Linux 2023 on EC2 with the instance role, IMDSv2 required, encrypted EBS,
- no inbound security group rules, and infra/ec2/user-data.sh as user data.
- 4. Test through SSM port forwarding, then open http://localhost:8000
- Local development
- Demo server with synthetic data (no AWS calls, listens on 127.0.0.1:8801 only)
- Important notes
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> Design choices: **No long-term

### Technology and requirements: Prerequisites

> An AWS account with

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 324,511 |
| TypeScript | 87,725 |
| Shell | 2,672 |
| HTML | 307 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/requirements.txt (capture: captured) — dependency clues: PyJWT, boto3, botocore, email-validator, fastapi, httpx, lark-oapi, pydantic, pydantic-settings, pypinyin, starlette, uvicorn
- frontend/package.json (capture: captured) — dependency clues: @types/react, @types/react-dom, @vitejs/plugin-react, antd, axios, react, react-dom, react-router-dom, typescript, vite

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-12-16T07:53:03Z
- Last pushed: 2026-12-14T03:24:29Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-for-kiro-self-service-with-feishu)
- [README](https://github.com/aws-samples/sample-for-kiro-self-service-with-feishu/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-for-kiro-self-service-with-feishu/issues)
- [Releases](https://github.com/aws-samples/sample-for-kiro-self-service-with-feishu/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
