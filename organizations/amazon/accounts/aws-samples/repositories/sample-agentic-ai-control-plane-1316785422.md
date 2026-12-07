# aws-samples/sample-agentic-ai-control-plane

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-ai-control-plane](https://github.com/aws-samples/sample-agentic-ai-control-plane)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-ai-control-plane/blob/main/README.md)
- README blob SHA: ed591efae9c90120b3a2dc071a3992d5df590d91
- README bytes captured: 28004
- README truncated at capture limit: False
- Repository ID: 1316785422
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:39:10+00:00

### Short excerpt (up to 300 words)

> Cognito issues JWTs (including **Node.js 20+** and **pnpm

### README headings

- Agentic AI Platform
- What you get
- Architecture
- Repository layout
- Prerequisites
- Deploy to AWS
- Step 0 — Configure your shell once
- CI/CD pipeline (CodeCommit, no local Docker)
- 1. Create the repo and push your code (local branch -> main)
- 2. Deploy the pipeline once — it self-updates on every push after this
- Sign in
- Assumes AWS_PROFILE and AWS_REGION are set (see Step 0)
- Optional: let this user create, edit, and delete personas
- Identity providers: Cognito only, or add Microsoft Entra ID SSO
- Assumes AWS_PROFILE and AWS_REGION are set (see Step 0)
- Verify they took (must NOT print REPLACE_AFTER_DEPLOY):
- Your Entra app-registration values (same ones from step 2)
- Locate the dashboard cluster + service (names are CDK-generated)
- Add/replace the three MICROSOFT_* vars on the "dashboard" container
- Confirm the three vars are present with real values before continuing
- Register the new revision and roll the service onto it
- Local development (for contributors)
- 1. Start local Postgres
- 2. Configure env
- Then copy the agent template (not covered by the helper):
- 3. Apply the schema and seed the example expense data into local Postgres
- 4. Start the dashboard + agent (hot reload)
- AWS credentials for local dev
- Re-export fresh credentials from your AWS profile into the env files
- Restart the dev server so it picks up the new credentials

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> Cognito issues JWTs (including

### Technology and requirements: Prerequisites

> **Node.js 20+** and **pnpm

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 2,222,799 |
| Dockerfile | 5,738 |
| CSS | 4,647 |
| JavaScript | 802 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/node, turbo
- apps/agent/Dockerfile (capture: captured)
- apps/agent/package.json (capture: captured) — dependency clues: @modelcontextprotocol/sdk, @package/aws-user-agent, @package/database, @prisma/adapter-pg, @prisma/client, @strands-agents/sdk, @types/express, dotenv, esbuild, express, tsx, typescript, vitest, zod
- apps/infra/package.json (capture: captured) — dependency clues: @aws-cdk/aws-bedrock-agentcore-alpha, @aws-cdk/aws-bedrock-alpha, @aws-sdk/client-cognito-identity-provider, @aws-sdk/client-verifiedpermissions, @package/database, @package/policy, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, esbuild, jest, ts-jest, ts-node, typescript
- apps/web/Dockerfile (capture: captured)
- apps/web/package.json (capture: captured) — dependency clues: @ariakit/react, @aws-sdk/client-agent-registry, @aws-sdk/client-bedrock-agentcore, @base-ui/react, @cedar-policy/cedar-wasm, @dnd-kit/core, @dnd-kit/modifiers, @dnd-kit/sortable, @dnd-kit/utilities, @emoji-mart/data, @monaco-editor/react, @orpc/client, @orpc/contract, @orpc/openapi, @orpc/server, @orpc/tanstack-query, @orpc/zod, @package/auth, @package/aws-user-agent, @package/database

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 12
- Forks at capture: 7
- Last updated: 2026-11-24T10:25:51Z
- Last pushed: 2026-11-18T06:19:17Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-ai-control-plane)
- [README](https://github.com/aws-samples/sample-agentic-ai-control-plane/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-ai-control-plane/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-ai-control-plane/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
