# aws-samples/sample-xrpl-agentic-payments

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-xrpl-agentic-payments](https://github.com/aws-samples/sample-xrpl-agentic-payments)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-xrpl-agentic-payments/blob/main/README.md)
- README blob SHA: ddfa365886dfaeb18a583e70100014c6f4ff068b
- README bytes captured: 23457
- README truncated at capture limit: False
- Repository ID: 1365141504
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:50:26+00:00

### Short excerpt (up to 300 words)

> There are three levels Browser -> Next.js AG-UI For local tests: Python

### README headings

- AgentCore + XRPL Cross-Border Transfer POC
- Quickstart
- Level 1: verify the source
- Level 2: drive the REST API locally
- Approve with the exact commitment: expect "status": "APPROVED"
- Level 3: end to end on AWS and XRPL Testnet
- AWS_DEFAULT_REGION in .env is the only place the deploy region lives; the
- default there is us-west-2 — edit it to deploy elsewhere.
- 1. Create Testnet wallets, trust lines, and liquidity; store 3 signer seeds.
- 2. Verify the ledger state and write the public wallet addresses to .env.
- 3. Deploy. deploy.sh reads the region and addresses from .env, and, after
- enabling the Runtime, writes web/.env.local from the stack's own outputs.
- First time per account: npx cdk bootstrap aws://<account-id>/<region from .env>
- 4. Create a sign-in user and start the app.
- Local AG-UI Runtime health check
- Demo walkthrough
- Example prompts
- Sign in
- Ask for a quote
- Quotes expire and refresh cleanly
- Create the intent — the model hands off immediately
- A human approves — outside the model's control
- Settlement, with links to the ledger
- Independently verifiable on XRPL Testnet
- What the sample includes
- What the registry is actually for
- Architecture and trust boundaries
- Repository layout
- Prerequisites
- Installing the prerequisites

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quickstart

> There are three levels

### Architecture and design: Architecture and trust boundaries

> Browser -> Next.js AG-UI

### Technology and requirements: Prerequisites

> For local tests: Python

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 251,332 |
| TypeScript | 117,596 |
| Shell | 14,263 |
| CSS | 10,994 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: PyJWT, ag-ui-protocol, ag-ui-strands, aws-opentelemetry-distro, bedrock-agentcore, boto3, fastapi, httpx, mangum, pydantic, pytest, pytest-asyncio, ruff, strands-agents, uvicorn, xrpl-py
- diagrams/requirements.txt (capture: captured) — dependency clues: matplotlib
- infra/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, ts-node, typescript, vitest
- web/package.json (capture: captured) — dependency clues: @ag-ui/client, @testing-library/react, @types/node, @types/react, @types/react-dom, aws-amplify, jsdom, next, react, react-dom, typescript, vitest

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: NOASSERTION
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-09-24T15:19:28Z
- Last pushed: 2026-12-04T14:01:34Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-xrpl-agentic-payments)
- [README](https://github.com/aws-samples/sample-xrpl-agentic-payments/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-xrpl-agentic-payments/issues)
- [Releases](https://github.com/aws-samples/sample-xrpl-agentic-payments/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
