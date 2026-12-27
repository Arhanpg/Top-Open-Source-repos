# amazon-connect/agentic-cx-designer-sdk

- Company: Amazon
- Account: amazon-connect
- Repository: https://github.com/amazon-connect/agentic-cx-designer-sdk
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T13:09:08+00:00

## Project purpose

TypeScript SDK client for Amazon Connect Agentic CX Designer — provides programmatic access to workspace resources including applications, flows, knowledge bases, guardrails, and more.

## Why this project is used

TypeScript SDK client for Amazon Connect Agentic CX Designer — provides programmatic access to workspace resources including applications, flows, knowledge bases, guardrails, and more.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Smithy, JavaScript, TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-connect-acxd-sdk, typescript, vitest
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: example-scripts/lib/client.js, example-scripts/lib/ensure.js, example-scripts/autocare-voice-assistant/application.js, example-scripts/autocare-voice-assistant/build-deploy.js

## Setup and usage

- Installation: npm install amazon-connect-acxd-sdk
- Usage: import { AgenticCXDesignerClient, ListApplicationsCommand } from "amazon-connect-acxd-sdk";
- Usage: const client = new AgenticCXDesignerClient({
- Usage: apiKey: "REPLACE_WITH_API_KEY",
- Usage: workspaceId: "REPLACE_WITH_WORKSPACE_ID", // required for workspace-scoped operations
- Usage: const response = await client.send(new ListApplicationsCommand({}));
- Usage: console.log(response.items);

## Limitations and caveats

- Security: See CONTRIBUTING for how to report security issues.

## Evidence and provenance

- README: https://github.com/amazon-connect/agentic-cx-designer-sdk/blob/main/README.md
- README SHA: 761a6c5f57c2d734be2e9beec406d7a5d0f7f11c
- Manifests: package.json, example-scripts/package.json
- Sampled source files: example-scripts/lib/client.js, example-scripts/lib/ensure.js, example-scripts/autocare-voice-assistant/application.js, example-scripts/autocare-voice-assistant/build-deploy.js
- Git tree state: captured
- Evidence fingerprint: 6faf6bd129820c22a4d287cefaabe773551306786c10fea0a9890e975771efab

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
