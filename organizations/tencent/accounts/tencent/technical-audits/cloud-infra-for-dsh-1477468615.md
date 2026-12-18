# Tencent/cloud-infra-for-dsh

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/cloud-infra-for-dsh
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:51:52+00:00

## Project purpose

DeepSeek Harness 插件：在对话中调用云厂商 OpenAPI。目前支持腾讯云全部产品（263 个产品、16,037 个 Action），写操作走 DSH 自带的审批，查询结果可以用内置的 Cloud View 组件（表格、图表、统计卡片等）展示。

## Why this project is used

DeepSeek Harness 插件：在对话中调用云厂商 OpenAPI。目前支持腾讯云全部产品（263 个产品、16,037 个 Action），写操作走 DSH 自带的审批，查询结果可以用内置的 Cloud View 组件（表格、图表、统计卡片等）展示。

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @deepseek-ai/cordis, @deepseek-ai/dsh-brand, @deepseek-ai/dsh-credentials, @deepseek-ai/dsh-error, @deepseek-ai/dsh-system-prompt, @deepseek-ai/dsh-tool-executor-native, @deepseek-ai/dsh-tools, @deepseek-ai/schemastery, @types/node, @types/react, @types/react-dom, echarts, esbuild, react, react-dom, tencentcloud-sdk-nodejs, tencentcloud-sdk-nodejs-common, tencentcloud-sdk-nodejs-intl-en, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/client/echarts/index.ts, src/providers/tencent/index.ts, src/client/chat-card.tsx, src/client/format.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/cloud-infra-for-dsh/blob/main/README.md
- README SHA: 0333d34419518da145f9f4e4f032a8b06824174f
- Manifests: package.json
- Sampled source files: src/client/echarts/index.ts, src/providers/tencent/index.ts, src/client/chat-card.tsx, src/client/format.ts
- Git tree state: captured
- Evidence fingerprint: 40d989e936c8abd3874d04943badca241042690a1238d3642e7a21b557f8e3a4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
