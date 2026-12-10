# aws-samples/sample-notiops

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-notiops](https://github.com/aws-samples/sample-notiops)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-notiops/blob/main/README.md)
- README blob SHA: 15c4628c196fe09af1313e231b77d7c7d4a5fcc4
- README bytes captured: 39273
- README truncated at capture limit: False
- Repository ID: 1321478494
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:23:50+00:00

### Short excerpt (up to 300 words)

> 🖥️ **Web console (read-only)**: Two ways to deploy Web console (browser) Customer

### README headings

- NotiOps
- Quick links
- Features
- Getting started
- Option A: one-click deploy — a browser is all you need
- Option B: `setup.sh` — the full install
- 1. Clone
- 2. Environment self-check (read-only, installs nothing; strongly recommended)
- 3. Deploy (CDK, one command; interactive on first run)
- First run: confirm AWS account → pick region → pick IM platforms
- (Slack / Feishu / DingTalk, multi-select) → dependency Layer build (pip, no
- container) → CDK bootstrap → synth → cdk deploy --all. Re-runs only patch
- deltas.
- IM credential secrets are created empty; if you enabled IM, fill them in after
- the deploy under Web Chat More → Admin → IM Integration (saving writes them to
- Secrets Manager), as the completion banner says.
- Deploy modes: single-account (default) vs multi-account
- Feature comparison
- Upgrading to a new version / deleting the environment
- Option A (one-click)
- Option B (`setup.sh`)
- Architecture (high-level)
- Contributing
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> 🖥️ **Web console (read-only)**:

### Getting started and usage: Getting started

> Two ways to deploy

### Architecture and design: Architecture (high-level)

> Web console (browser) Customer

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 6,859,198 |
| TypeScript | 4,028,738 |
| JavaScript | 2,354,844 |
| Shell | 506,301 |
| CSS | 151,195 |
| Dockerfile | 5,692 |
| HTML | 522 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- requirements.txt (capture: captured) — dependency clues: aws-lambda-powertools, boto3, defusedxml
- agent/pyproject.toml (capture: captured) — dependency clues: bedrock-agentcore, boto3, strands-agents
- cost_mcp/requirements.txt (capture: captured) — dependency clues: annotated-types, anyio, attrs, boto3, botocore, cffi, click, cryptography, h11, httpcore2, httpx2, idna, jmespath, jsonschema, jsonschema-specifications, mangum, mcp, mcp-types, opentelemetry-api, pycparser
- infra/package.json (capture: captured) — dependency clues: @types/jest, @types/node, @types/source-map-support, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- bff/web-chat/package.json (capture: captured) — dependency clues: @aws-crypto/sha256-js, @aws-sdk/client-apigatewayv2, @aws-sdk/client-athena, @aws-sdk/client-backup, @aws-sdk/client-bedrock, @aws-sdk/client-bedrock-agentcore, @aws-sdk/client-bedrock-runtime, @aws-sdk/client-budgets, @aws-sdk/client-cloudformation, @aws-sdk/client-cloudwatch, @aws-sdk/client-cognito-identity-provider, @aws-sdk/client-cost-and-usage-report-service, @aws-sdk/client-cost-explorer, @aws-sdk/client-cost-optimization-hub, @aws-sdk/client-devops-agent, @aws-sdk/client-dynamodb, @aws-sdk/client-ec2, @aws-sdk/client-eks, @aws-sdk/client-elasticache, @aws-sdk/client-emr

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 9
- Forks at capture: 2
- Last updated: 2026-11-02T07:29:15Z
- Last pushed: 2026-11-02T07:29:12Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-notiops)
- [README](https://github.com/aws-samples/sample-notiops/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-notiops/issues)
- [Releases](https://github.com/aws-samples/sample-notiops/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
