# Tencent/yuanbao-openclaw-plugin

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/yuanbao-openclaw-plugin
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:13:48+00:00

## Project purpose

--- summary: "Yuanbao bot overview, features, and configuration" read_when: title: Yuanbao ---

## Why this project is used

--- summary: "Yuanbao bot overview, features, and configuration" read_when: title: Yuanbao ---

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/node, @types/ws, cos-nodejs-sdk-v5, openclaw, protobufjs, ws
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/access/ws/index.ts, src/business/actions/index.ts, src/business/commands/command-sync/index.ts, src/business/commands/log-upload/index.ts

## Setup and usage

- Quick start: > **Requires OpenClaw 2026.4.10 or above.** Run openclaw --version to check. Upgrade with openclaw update.
- Quick start: openclaw channels add --channel yuanbao --token "appKey:appSecret"
- Quick start: The --token value uses colon-separated appKey:appSecret format. You can obtain these from the Yuanbao app by creating a robot in your application settings.
- Quick start: openclaw gateway restart

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/yuanbao-openclaw-plugin/blob/main/README.md
- README SHA: c0a6b43b0905e1fc7764ab53d71f89471014c180
- Manifests: package.json
- Sampled source files: src/access/ws/index.ts, src/business/actions/index.ts, src/business/commands/command-sync/index.ts, src/business/commands/log-upload/index.ts
- Git tree state: captured
- Evidence fingerprint: 15f63a9af058b093c577b064f8bd01eac16aaf382c18a2cc6d356f64419c7efa

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
