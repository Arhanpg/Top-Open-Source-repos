# Tencent/cls-mcp-server

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/cls-mcp-server
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:56:56+00:00

## Project purpose

**English** | 中文

## Why this project is used

Tencent Cloud Log Service (CLS) MCP Server

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @commitlint/cli, @commitlint/config-conventional, @modelcontextprotocol/sdk, @types/express, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitest/coverage-v8, dotenv, eslint, eslint-config-tencent, eslint-import-resolver-typescript, eslint-plugin-import, eslint-plugin-prettier, express, globals, husky, lint-staged, moment, moment-timezone, prettier, tencentcloud-sdk-nodejs-cls, tencentcloud-sdk-nodejs-common, tencentcloud-sdk-nodejs-region, ts-loader, typescript, vitest, webpack, webpack-cli, webpack-node-externals, zod
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, src/__tests__/alarm-tools.test.ts, src/__tests__/http-transport.test.ts, src/__tests__/log-enhancement-tools.test.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: > ⚠️ **Read this before exposing the server over a network.**
- Security: This server runs with a **single set of Tencent Cloud credentials** (TENCENTCLOUD_SECRET_ID / TENCENTCLOUD_SECRET_KEY). Anyone who can reach the http / sse endpoint can invoke every tool and read **all logs those credentials are allowed to access**. Authentication and network isolation are therefore the deployer's responsibility.
- Security: **Security is expected to be provided by how you deploy the server.** You are responsible for ensuring the endpoint is not reachable by untrusted parties — for example by:
- Security: - Deploying inside a VPC / private network and never exposing it to the public internet.
- Security: - Placing it behind an API gateway, reverse proxy, or ingress that enforces authentication (SSO / JWT / mTLS / IP allowlist).
- Security: - Restricting the credentials to a **least-privilege** CAM sub-account (only the CLS actions and resources actually needed).

## Evidence and provenance

- README: https://github.com/Tencent/cls-mcp-server/blob/main/README.md
- README SHA: e3e3a54ff6ebcd9a87a95fd6b1c3f0d83652802e
- Manifests: Dockerfile, package.json
- Sampled source files: src/index.ts, src/__tests__/alarm-tools.test.ts, src/__tests__/http-transport.test.ts, src/__tests__/log-enhancement-tools.test.ts
- Git tree state: captured
- Evidence fingerprint: c764abc22875cf972a4a26f5368ee0e76ebabf759f8c1ff0bb4989ef319a48fe

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
