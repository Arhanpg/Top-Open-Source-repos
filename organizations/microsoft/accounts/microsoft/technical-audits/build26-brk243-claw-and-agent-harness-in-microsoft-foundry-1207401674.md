# microsoft/Build26-BRK243-claw-and-agent-harness-in-microsoft-foundry

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Build26-BRK243-claw-and-agent-harness-in-microsoft-foundry
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T21:10:07+00:00

## Project purpose

Go deep on multi-agent systems built on Microsoft Foundry, featuring Claw agent patterns and the hosted agents architecture. Explore long-running agents with triggers, state management, and file access—all natively supported on Foundry. See how coding agents built with GitHub Copilot SDK and Claude Agent SDK integrate into multi-agent workflows using Microsoft Agent Framework. Learn how to coordinate, host, and operate these systems with observability and continuous evals.

## Why this project is used

Resources for building and deploying agents using Claw and agent harness in Microsoft Foundry — patterns for agent orchestration, testing, and production deployment. From Microsoft Build 2026.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, Bicep, Python, PowerShell, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: azure-ai-agentserver-core, azure-ai-agentserver-invocations, azure-identity, mcp
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Hermes-Foundry/agent/main.py, src/Agent-Harness/ConsoleReactiveComponents/AnsiEscapes.cs, src/Agent-Harness/ConsoleReactiveComponents/ListSelection.cs, src/Agent-Harness/ConsoleReactiveComponents/TextInput.cs

## Setup and usage

- 🏠 Getting started in your own environment: If you're following these steps at your own pace:
- 🏠 Getting started in your own environment: - Clone this repository
- 🏠 Getting started in your own environment: - Set up your development environment
- 🏠 Getting started in your own environment: - Configure Azure AI environment variables (see "Run the Agent Harness samples" below)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/Build26-BRK243-claw-and-agent-harness-in-microsoft-foundry/blob/main/README.md
- README SHA: 6a2f85deb3ef218c10f670fc9ef1da8370885c18
- Manifests: src/Hermes-Foundry/agent/Dockerfile, src/Hermes-Foundry/agent/requirements.txt, src/Workstream-Manager-Autopilot/src/workstream_manager_agent/foundry-infra/Dockerfile
- Sampled source files: src/Hermes-Foundry/agent/main.py, src/Agent-Harness/ConsoleReactiveComponents/AnsiEscapes.cs, src/Agent-Harness/ConsoleReactiveComponents/ListSelection.cs, src/Agent-Harness/ConsoleReactiveComponents/TextInput.cs
- Git tree state: captured
- Evidence fingerprint: 9d74f835dbe93a4d9c56299413b7c61c8c1d6145d0b079ee561dc1e1544de2e6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
