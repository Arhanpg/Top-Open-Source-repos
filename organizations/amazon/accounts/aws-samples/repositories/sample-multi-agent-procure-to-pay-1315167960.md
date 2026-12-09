# aws-samples/sample-multi-agent-procure-to-pay

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-multi-agent-procure-to-pay](https://github.com/aws-samples/sample-multi-agent-procure-to-pay)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-multi-agent-procure-to-pay/blob/main/README.md)
- README blob SHA: 916ef9bc2ab96460a9ec6dd91e0eebd51beeb03b
- README bytes captured: 16659
- README truncated at capture limit: False
- Repository ID: 1315167960
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Multi-agent procure-to-pay automation on Amazon Bedrock AgentCore. Eight autonomous agents turn a natural-language request into a validated, sourced, and approved purchase order, then follow it through goods receipt, three-way invoice matching, and optimized payment.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T19:02:52+00:00

### Short excerpt (up to 300 words)

> Five design decisions define

### README headings

- ARIA — Agentic Procure-to-Pay on Amazon Bedrock AgentCore
- Meet the fleet
- See it work
- Data
- Try it in five minutes (locally)
- Architecture
- Project structure
- Prerequisites
- Deploying to AWS
- Before you start
- 1. Deploy infrastructure
- Stack 1: ERPNext — VPC, EC2, RDS MariaDB, ElastiCache Redis, ALB (external + internal)
- Stack 2: ARIA Platform — Cognito, API Gateway, Lambdas, AgentCore (7 runtimes),
- MCP Gateway, Cedar policies, Bedrock Guardrail, DynamoDB, S3/CloudFront
- 2. Configure ERPNext (manual — wizard required)
- 3. Set up the demo environment
- Edit .env: set ERPNEXT_URL, ERPNEXT_PASSWORD, ERPNEXT_USER_PASSWORD
- 4. Wire up Cognito ↔ ERPNext SSO (manual — callback URL)
- 5. Attach an Automated Reasoning policy (manual — Bedrock console)
- 6. Deploy the frontend
- Optional: enable one-click quick-login on the demo Login page
- 7. Enable simulation (optional)
- Manual steps, at a glance
- Local development
- Backend
- Frontend
- Tests
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> Five design decisions define

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 705,440 |
| TypeScript | 492,260 |
| Shell | 8,446 |
| CSS | 4,683 |
| Cedar | 3,998 |
| Dockerfile | 2,518 |
| Makefile | 2,124 |
| JavaScript | 1,636 |
| HTML | 724 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/Dockerfile (capture: captured)
- backend/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, fastapi, hypothesis, mangum, moto, pydantic, pydantic-settings, python-multipart, pyyaml, requests, strands-agents, strands-agents-tools, uvicorn
- frontend/package.json (capture: captured) — dependency clues: @aws-crypto/sha256-browser, @eslint/js, @radix-ui/react-collapsible, @radix-ui/react-dialog, @radix-ui/react-popover, @radix-ui/react-slot, @radix-ui/react-tabs, @radix-ui/react-tooltip, @smithy/protocol-http, @smithy/signature-v4, @tailwindcss/vite, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, aws-amplify, class-variance-authority, clsx, eslint, eslint-plugin-react-hooks
- infra/package.json (capture: captured) — dependency clues: @aws-cdk/aws-bedrock-agentcore-alpha, @types/node, aws-cdk, aws-cdk-lib, constructs, typescript
- local/Makefile (capture: captured)
- utilities/requirements.txt (capture: captured) — dependency clues: boto3, faker, fpdf2, python-dotenv, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 6
- Forks at capture: 5
- Last updated: 2026-12-04T13:24:08Z
- Last pushed: 2026-12-04T16:37:39Z
- Topics: agentcore, agents, bedrock, erp, erpnext

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-multi-agent-procure-to-pay)
- [README](https://github.com/aws-samples/sample-multi-agent-procure-to-pay/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-multi-agent-procure-to-pay/issues)
- [Releases](https://github.com/aws-samples/sample-multi-agent-procure-to-pay/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
