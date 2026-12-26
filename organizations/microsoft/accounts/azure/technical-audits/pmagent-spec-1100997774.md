# Azure/PMAgent-Spec

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/PMAgent-Spec
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T09:03:47+00:00

## Project purpose

PMAgent-Spec is an MCP (Model Context Protocol) server that delivers PMAgent content specs (Monday Minutes, revision histories, OKR reports, SDK READMEs, etc.) to GitHub Copilot or any MCP-capable client. The companion VS Code extension auto-registers the hosted server and drops the pmagent-orchestrator agent template into your repo so Copilot can immediately call the PMAgent tools.

## Why this project is used

PMAgent-Spec is an MCP (Model Context Protocol) server that delivers PMAgent content specs (Monday Minutes, revision histories, OKR reports, SDK READMEs, etc.) to GitHub Copilot or any MCP-capable client. The companion VS Code extension auto-registers the hosted server and drops the pmagent-orchestrator agent template into your repo so Copilot can immediately call the PMAgent tools.

## Core features

- Serves spec templates and writing guardrails through content_generation_best_practice, list_specs, and fetch_spec.: Serves spec templates and writing guardrails through content_generation_best_practice, list_specs, and fetch_spec.
  - Evidence: README.md#What it does
- Documents telemetry helpers through get_tool_manifest, mapping each spec to the right GitHub, Azure DevOps, or Power BI MCP calls.: Documents telemetry helpers through get_tool_manifest, mapping each spec to the right GitHub, Azure DevOps, or Power BI MCP calls.
  - Evidence: README.md#What it does
- Provides an extension that registers the remote server at activation (no manual JSON edits required).: Provides an extension that registers the remote server at activation (no manual JSON edits required).
  - Evidence: README.md#What it does

## Technology stack

- Languages: Python, TypeScript, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/node, @types/vscode, mcp, pyyaml, requests, typescript, uvicorn
- Build/package tools: Docker build configuration, npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/server.py, vscode-extension/src/extension.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/PMAgent-Spec/blob/main/README.md
- README SHA: 383437a9b993e78188cffdc3c090b1a61e789725
- Manifests: Dockerfile, src/requirements.txt, vscode-extension/package.json
- Sampled source files: src/server.py, vscode-extension/src/extension.ts
- Git tree state: captured
- Evidence fingerprint: c146ac20e605d7d1571a2aeed24d5215d68f8ede4782dfa376328ac47c248e6e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
