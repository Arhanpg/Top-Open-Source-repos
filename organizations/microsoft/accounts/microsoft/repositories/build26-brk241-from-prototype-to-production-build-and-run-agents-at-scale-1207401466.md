# microsoft/Build26-BRK241-from-prototype-to-production-build-and-run-agents-at-scale

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/Build26-BRK241-from-prototype-to-production-build-and-run-agents-at-scale](https://github.com/microsoft/Build26-BRK241-from-prototype-to-production-build-and-run-agents-at-scale)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/Build26-BRK241-from-prototype-to-production-build-and-run-agents-at-scale/blob/main/README.md)
- README blob SHA: ad8caef59b88a323e55fd2d77a606fce4c40497a
- README bytes captured: 13784
- README truncated at capture limit: False
- Repository ID: 1207401466
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Engineering patterns for taking AI agents to production — deployment, tools, memory, long-running work, human oversight, and observability at scale. From Microsoft Build 2026.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-28T20:47:34+00:00

### Short excerpt (up to 300 words)

> Taking an AI agent You can deploy both

### README headings

- [Microsoft Build 2026](https://build.microsoft.com)
- 🚀 BRK241: From Prototype to Production — Build and Run Agents at Scale
- Session Description
- 🚀 Getting started
- Install the Foundry agents azd extension (first time only)
- Log in and select the subscription that will host the project
- Provision the Foundry project, model deployment, ACR, and App Insights
- Bash / macOS / Linux
- PowerShell (Windows)
- Connect the two agents (multi-agent)
- 1. Both agents must be deployed first (azd deploy above does both)
- 2. Point the coordinator at the field-ops agent's Responses endpoint
- 3. Grant the coordinator's managed identity permission to invoke the
- field-ops hosted agent (Foundry User on the project / agent), then redeploy
- 🎬 Running the demo
- field-ops-agent — voice-enabled field assistant
- fibey-coordinator — long-running network ops coordinator
- 🧠 Learning Outcomes
- 💬 Keep Learning with Copilot
- 💻 Technologies Used
- 📚 Resources and Next Steps
- 🌟 Microsoft Learn MCP Server
- Content Owners
- Contributing
- Trademarks

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Session Description

> Taking an AI agent

### Getting started and usage: 🚀 Getting started

> You can deploy both

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 227,413 |
| Bicep | 105,260 |
| PowerShell | 3,229 |
| Shell | 3,204 |
| Dockerfile | 704 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- src/fibey-coordinator/Dockerfile (capture: captured)
- src/fibey-coordinator/requirements.txt (capture: captured) — dependency clues: agent-framework-core, agent-framework-durabletask, agent-framework-foundry, agent-framework-openai, aiohttp, azure-ai-agentserver-core, azure-ai-agentserver-responses, azure-identity, azure-storage-blob, durabletask, durabletask-azuremanaged, httpx, python-dotenv, requests
- src/field-ops-agent/Dockerfile (capture: captured)
- src/field-ops-agent/requirements.txt (capture: captured) — dependency clues: agent-framework-core, agent-framework-foundry, agent-framework-openai, azure-ai-agentserver-core, azure-ai-agentserver-responses, azure-identity, debugpy, httpx, mcp, python-dotenv

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 10
- Forks at capture: 11
- Last updated: 2026-09-02T20:48:08Z
- Last pushed: 2026-08-19T20:50:08Z
- Topics: agent-orchestration, ai-agents, azure-ai-foundry, build-2026, microsoft-build, observability, production-ai

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/Build26-BRK241-from-prototype-to-production-build-and-run-agents-at-scale)
- [README](https://github.com/microsoft/Build26-BRK241-from-prototype-to-production-build-and-run-agents-at-scale/blob/main/README.md)
- [Issues](https://github.com/microsoft/Build26-BRK241-from-prototype-to-production-build-and-run-agents-at-scale/issues)
- [Releases](https://github.com/microsoft/Build26-BRK241-from-prototype-to-production-build-and-run-agents-at-scale/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
