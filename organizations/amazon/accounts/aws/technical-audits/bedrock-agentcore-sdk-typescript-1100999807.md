# aws/bedrock-agentcore-sdk-typescript

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/bedrock-agentcore-sdk-typescript
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:23:16+00:00

## Project purpose

&nbsp;&nbsp;|&nbsp;&nbsp; &nbsp;&nbsp;|&nbsp;&nbsp;

## Why this project is used

&nbsp;&nbsp;|&nbsp;&nbsp; &nbsp;&nbsp;|&nbsp;&nbsp;

## Core features

- **Runtime** — Secure, session-isolated compute → Examples: **Runtime** — Secure, session-isolated compute → Examples
  - Evidence: README.md#Features
- **A2A** — Agent-to-agent communication on the A2A protocol path → Guide: **A2A** — Agent-to-agent communication on the A2A protocol path → Guide
  - Evidence: README.md#Features
- **Code Interpreter** — Execute Python/JS/TS in a sandbox → Examples: **Code Interpreter** — Execute Python/JS/TS in a sandbox → Examples
  - Evidence: README.md#Features
- **Browser** — Cloud-based web automation → Examples: **Browser** — Cloud-based web automation → Examples
  - Evidence: README.md#Features
- **Web Search** — Search the web through a Gateway connector target → Guide: **Web Search** — Search the web through a Gateway connector target → Guide
  - Evidence: README.md#Features
- **Identity** — Manage API keys and OAuth tokens → Examples: **Identity** — Manage API keys and OAuth tokens → Examples
  - Evidence: README.md#Features
- **Memory** — Persistent knowledge across sessions → Guide: **Memory** — Persistent knowledge across sessions → Guide
  - Evidence: README.md#Features
- **Gateway** — Transform APIs into MCP tools (coming soon): **Gateway** — Transform APIs into MCP tools (coming soon)
  - Evidence: README.md#Features
- **Observability** — OpenTelemetry tracing (coming soon): **Observability** — OpenTelemetry tracing (coming soon)
  - Evidence: README.md#Features

## Technology stack

- Languages: TypeScript, JavaScript, Python, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @a2a-js/sdk, @ai-sdk/amazon-bedrock, @aws-crypto/sha256-js, @aws-sdk/client-bedrock-agentcore, @aws-sdk/client-bedrock-agentcore-control, @aws-sdk/client-cognito-identity-provider, @aws-sdk/credential-providers, @aws-sdk/protocol-http, @aws-sdk/signature-v4, @aws-sdk/types, @aws-sdk/util-endpoints, @bedrock-agentcore/sdk, @eslint/js, @fastify/sse, @fastify/websocket, @modelcontextprotocol/client, @modelcontextprotocol/sdk, @opentelemetry/api, @opentelemetry/sdk-trace-base, @opentelemetry/sdk-trace-node, @smithy/protocol-http, @smithy/signature-v4, @smithy/types, @smithy/util-utf8, @strands-agents/sdk, @testing-library/dom, @testing-library/jest-dom, @testing-library/react, @types/express, @types/node, @types/react, @types/react-dom, @types/supertest, @types/ws, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitest/coverage-v8, ai, eslint, eslint-plugin-tsdoc, express, fastify, husky, jsdom, lint-staged, playwright, prettier, react, react-dom, supertest, tsx, typescript, vitest, ws, zod
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/identity/index.ts, src/index.ts, src/memory/integrations/strands/index.ts, src/runtime/a2a/app.ts

## Setup and usage

- Quick Start: npm install bedrock-agentcore @strands-agents/sdk
- Quick Start: import { BedrockAgentCoreApp } from 'bedrock-agentcore/runtime'
- Quick Start: import { Agent, BedrockModel } from '@strands-agents/sdk'
- Quick Start: import { z } from 'zod'
- Quick Start: const agent = new Agent({
- Quick Start: model: new BedrockModel({ modelId: 'global.amazon.nova-2-lite-v1:0' }),
- Quick Start: const app = new BedrockAgentCoreApp({
- Quick Start: requestSchema: z.object({ prompt: z.string() }),

## Limitations and caveats

- Framework Compatibility: The SDK is designed to work with any agent framework. Here's how:
- Framework Compatibility: - **Runtime** — Deploy agents built with any framework. The BedrockAgentCoreApp accepts any request handler — plug in Strands Agents, Vercel AI SDK, LangChain, or your own custom logic.
- Framework Compatibility: - **Tools** — Code Interpreter and Browser tools include built-in integrations for Strands Agents and Vercel AI SDK, so tools can be passed directly to those frameworks' agents. For other frameworks, use the core clients (CodeInterpreter, PlaywrightBrowser) directly and wire them into your own tool definitions.
- Framework Compatibility: - **Identity** — Credential wrappers (withAccessToken, withApiKey) work with any async function, regardless of framework.

## Evidence and provenance

- README: https://github.com/aws/bedrock-agentcore-sdk-typescript/blob/main/README.md
- README SHA: 7c66b8f6821f883f2d971784d6f8f57013eb4038
- Manifests: package.json, test-package/package.json
- Sampled source files: src/identity/index.ts, src/index.ts, src/memory/integrations/strands/index.ts, src/runtime/a2a/app.ts
- Git tree state: captured
- Evidence fingerprint: aba107d61b3f13c7b34ea89d319b2320c19904ab6788c71497843e2fed161851

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
