# Azure/Kaito-Exec-Docs

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Kaito-Exec-Docs
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:46:09+00:00

## Project purpose

This repository is a playground for **end-to-end KAITO workloads on AKS**, built around **Executable Docs** – self-testing markdown playbooks that take you from an empty subscription to a running, app-ready model endpoint.

## Why this project is used

E2E Executable Docs for Kubernetes AI Toolchain Operator (KAITO)

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HTML, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: scripts/test.sh

## Setup and usage

- Getting Started: Documentation and guides are available in the docs/ directory. A good starting sequence is:
- Getting Started: 1. docs/Create_AKS.md – create a suitable AKS cluster.
- Getting Started: 2. docs/Check_VM_Quota.md – validate GPU quota.
- Getting Started: 3. docs/Install_Kaito_On_AKS.md – install KAITO on your AKS cluster.
- Getting Started: 4. docs/incubation/Deploy_Kaito_Workspace.md – deploy a KAITO workspace and model.
- Getting Started: Once you have a stable, testable KAITO endpoint, you can build applications (chat, RAG, agents, vision, streaming, etc.) on top.
- MCP Server (innovation-engine-mcp) – Developer Quick Start: The innovation-engine-mcp/ folder contains an experimental MCP server that can be used to surface KAITO and Executable Doc workflows.
- MCP Server (innovation-engine-mcp) – Developer Quick Start: First, scaffold and validate a simple MCP server using KMCP:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/Kaito-Exec-Docs/blob/main/README.md
- README SHA: 4afc7b50421e7a49fe1fa243b58f7d4679d76883
- Manifests: none
- Sampled source files: scripts/test.sh
- Git tree state: captured
- Evidence fingerprint: 6bff825301e220b8aa42d5d0e2fe73975732103ae2f69b649339afb2373b74f6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
