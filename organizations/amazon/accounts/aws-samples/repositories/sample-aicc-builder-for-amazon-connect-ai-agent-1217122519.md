# aws-samples/sample-aicc-builder-for-amazon-connect-ai-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aicc-builder-for-amazon-connect-ai-agent](https://github.com/aws-samples/sample-aicc-builder-for-amazon-connect-ai-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aicc-builder-for-amazon-connect-ai-agent/blob/main/README.md)
- README blob SHA: 974c2040cdb680f76ffbb258db5c3e2ad8191f6d
- README bytes captured: 104110
- README truncated at capture limit: False
- Repository ID: 1217122519
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AICC(AI Contact Center) Builder is an open source Agentic AI webapp that builds all the required assets you need to build a comprehensive, Amazon Connect Customer self-service AI Agent.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-15T05:54:00+00:00

### Short excerpt (up to 300 words)

> AICC Builder is an skills/aicc-builder-skill/scripts/install.sh claude user Already running your own AWS CLI 2.x (>= To report a security

### README headings

- AICC Builder
- Demo
- What's New in v3.1 — ACXD only: just the Agentic CX Designer application
- What is AICC Builder?
- Input → Output
- Why?
- How It Works
- Step 1 — Deploy (~10 min)
- Step 2 — Conversation (~1 hour)
- Step 3 — Generated Assets
- Step 4 — Workshop
- Use it as a CLI Skill (no deployment)
- Claude Code (personal) — promotes SKILL.md and installs to ~/.claude/skills/
- Kiro
- Architecture
- Quick Start
- Prerequisites
- Deploy
- Full deployment (default: Seoul ap-northeast-2)
- Deploy to a different region
- Named stage (separate stacks, e.g. for staging alongside prod)
- Local Development
- wscat -c "ws://localhost:8080/ws?sessionId=test-1"
- Create Admin User
- UserPoolId is printed by deploy.sh
- NOTE: the pool uses email as an ALIAS, so `--username` must NOT be an email
- address (Cognito rejects it with InvalidParameterException). Use a plain
- username and attach the email as an attribute — `email_verified=true` is what
- makes sign-in by email (and the "Forgot password?" flow) work.
- Cost

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: What is AICC Builder?

> AICC Builder is an

### Getting started and usage: Claude Code (personal) — promotes SKILL.md and installs to ~/.claude/skills/

> skills/aicc-builder-skill/scripts/install.sh claude user

### Architecture and design: What's New in v3.1 — ACXD only: just the Agentic CX Designer application

> Already running your own

### Technology and requirements: Prerequisites

> AWS CLI 2.x (>=

### Limitations and security: Security

> To report a security

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 4,281,978 |
| TypeScript | 770,820 |
| Shell | 477,532 |
| JavaScript | 269,614 |
| CSS | 5,284 |
| Dockerfile | 1,343 |
| HTML | 687 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- frontend/package.json (capture: captured) — dependency clues: @aws-sdk/client-cognito-identity, @dagrejs/dagre, @radix-ui/react-checkbox, @radix-ui/react-dialog, @radix-ui/react-scroll-area, @radix-ui/react-tabs, @tailwindcss/typography, @types/dompurify, @types/react, @types/react-dom, @types/react-syntax-highlighter, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitejs/plugin-react, @xyflow/react, amazon-cognito-identity-js, autoprefixer, clsx, dompurify, eslint
- infrastructure/package.json (capture: captured) — dependency clues: @cdklabs/generative-ai-cdk-constructs, @types/node, aws-cdk, aws-cdk-lib, constructs, source-map-support, typescript
- backend/ecs/Dockerfile (capture: captured)
- backend/ecs/requirements.txt (capture: captured) — dependency clues: PyMySQL, PyPDF2, PyYAML, aws-xray-sdk, boto3, cfn-lint, fastapi, mcp, mcp-proxy-for-aws, openapi-spec-validator, openpyxl, oracledb, psycopg2-binary, pydantic, python-docx, python-jose, python-tds, requests, strands-agents, strands-agents-tools
- backend/ecs/src/templates/acxd_runner/package.json (capture: captured) — dependency clues: amazon-connect-acxd-sdk
- skills/aicc-builder-skill/resources/templates/acxd_runner/package.json (capture: captured) — dependency clues: amazon-connect-acxd-sdk

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 23
- Forks at capture: 10
- Last updated: 2026-12-04T13:58:47Z
- Last pushed: 2026-12-11T20:57:47Z
- Topics: agentic-ai, agentic-coding, ai-agents, amazon-connect, aws, call-centers, contact-centers-and-telephony

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aicc-builder-for-amazon-connect-ai-agent)
- [README](https://github.com/aws-samples/sample-aicc-builder-for-amazon-connect-ai-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aicc-builder-for-amazon-connect-ai-agent/issues)
- [Releases](https://github.com/aws-samples/sample-aicc-builder-for-amazon-connect-ai-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
