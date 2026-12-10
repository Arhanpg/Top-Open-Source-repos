# aws-samples/sample-sfc-agentic-control-plane

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-sfc-agentic-control-plane](https://github.com/aws-samples/sample-sfc-agentic-control-plane)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-sfc-agentic-control-plane/blob/main/README.md)
- README blob SHA: fdc04c239ed37d312fd2ee68c62634fabeda23fd
- README bytes captured: 44970
- README truncated at capture limit: False
- Repository ID: 1015459441
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AI assisted SFC config creation, deployment and operation.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:32:48+00:00

### Short excerpt (up to 300 words)

> SFC Agentic Control Plane Each Launch Package provisions

### README headings

- Table of Contents
- Deployment & Quickstart
- 1. Deploy the CDK Stack
- 2. Access the CloudFront App
- 3. Log in with Cognito
- User Task & Action Sequence
- Sequence Legend
- Phase 1 — Config Creation
- Phase 2 — Focus & Launch Package Creation
- Phase 3 — Edge Deployment
- Phase 4 — Runtime Monitoring & Control
- Phase 5 — AI-Assisted Remediation
- Launch Packages
- Runtime Controls & Monitoring
- Live Channel Value Telemetry
- AI-Assisted Remediation
- AI-Guided Config Generation
- MCP Server — SFC Specification Tools
- Agent Tools (Internal)
- `aws-sfc-runtime-agent` (Edge)
- IoT Security Model
- Project Structure
- Appendix — Local Development UI Setup
- `ui/.env.local` — required variables
- API Gateway invoke URL  (CDK output: SfcControlPlaneApiUrl)
- Cognito Hosted UI base URL  (CDK output: CognitoHostedUiDomain)
- Cognito App Client ID  (CDK output: CognitoUserPoolClientId)
- OAuth2 redirect URI — must match a registered callback URL in the Cognito app client.
- Use http://localhost:5173/ for local dev.
- For production the CDK stack automatically sets this to the CloudFront URL.

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> SFC Agentic Control Plane

### Limitations and security: IoT Security Model

> Each Launch Package provisions

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 398,704 |
| TypeScript | 342,354 |
| Shell | 7,660 |
| CSS | 4,338 |
| Batchfile | 3,712 |
| HTML | 969 |
| JavaScript | 819 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/js-yaml, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, js-yaml, ts-node, typescript
- src/requirements.txt (capture: captured) — dependency clues: GitPython, PyPDF2, bedrock-agentcore, black, boto3, fastmcp, jmespath, markdown, matplotlib, mcp, openpyxl, pandas, python-docx, python-dotenv, strands-agents, strands-agents-tools, striprtf
- src/edge/pyproject.toml (capture: captured) — dependency clues: aws-opentelemetry-distro, awsiotsdk, boto3, opentelemetry-api, opentelemetry-exporter-otlp-proto-http, opentelemetry-sdk, requests
- src/ui/package.json (capture: captured) — dependency clues: @monaco-editor/react, @tanstack/react-query, @types/react, @types/react-dom, @vitejs/plugin-react, autoprefixer, axios, chart.js, chartjs-adapter-date-fns, date-fns, monaco-editor, postcss, react, react-chartjs-2, react-dom, react-markdown, react-router-dom, remark-gfm, tailwindcss, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Unknown
- Stars at capture: 9
- Forks at capture: 3
- Last updated: 2026-09-04T14:11:58Z
- Last pushed: 2026-05-29T06:47:12Z
- Topics: agentic, ai, aws, mcp, sfc

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-sfc-agentic-control-plane)
- [README](https://github.com/aws-samples/sample-sfc-agentic-control-plane/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-sfc-agentic-control-plane/issues)
- [Releases](https://github.com/aws-samples/sample-sfc-agentic-control-plane/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
