# baidu/aiqicha-dsh-mcp-legal-oauth

- Company: Baidu
- Account: baidu
- Repository: https://github.com/baidu/aiqicha-dsh-mcp-legal-oauth
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T09:45:41+00:00

## Project purpose

A DeepSeek Harness (DSH) plugin that connects the "Aiqicha Legal Expert" MCP service to DSH through OAuth sign-in.

## Why this project is used

A DeepSeek Harness (DSH) plugin that connects the "Aiqicha Legal Expert" MCP service to DSH through OAuth sign-in.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: @deepseek-ai/cordis, @deepseek-ai/dsh-credentials, @deepseek-ai/dsh-tools, @deepseek-ai/schemastery, eslint
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/index.js, lib/authorize.js, lib/callback.js, lib/config.js

## Setup and usage

- Usage: The package is published to npm as aiqicha-dsh-mcp-legal-oauth. Install it into a DSH profile; a global npm install -g is not picked up by DSH.

## Limitations and caveats

- Security: - Only https URLs are accepted, except loopback addresses. The authorization server metadata and every endpoint are validated.
- Security: - The callback server listens on 127.0.0.1 only and accepts GET /callback only. A request with a mismatched state is rejected and does not consume the authorization.
- Security: - Authorization codes, tokens and PKCE verifiers never appear in logs or error messages.
- Security: - A failed revocation does not block local cleanup.

## Evidence and provenance

- README: https://github.com/baidu/aiqicha-dsh-mcp-legal-oauth/blob/main/README.md
- README SHA: 73be5208c1e4f708a85877a3be0340571ae89f2b
- Manifests: package.json
- Sampled source files: lib/index.js, lib/authorize.js, lib/callback.js, lib/config.js
- Git tree state: captured
- Evidence fingerprint: fb1aefd54b6c112eff3fd5b6ab4ad3f4e038530cd0ec806c0748e47498743b41

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
