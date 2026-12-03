# microsoft/fleet-ops-copilot

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/fleet-ops-copilot](https://github.com/microsoft/fleet-ops-copilot)
- Default branch: master
- README: [Open upstream README](https://github.com/microsoft/fleet-ops-copilot/blob/master/README.md)
- README blob SHA: ab5ed2a0d77a7c5914da600ad1d989b0aa46c051
- README bytes captured: 23438
- README truncated at capture limit: False
- Repository ID: 1367287603
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A real-time bus fleet operations solution that ingests live telemetry into Microsoft Fabric,  monitors for incidents using a Fabric Operations Agent, and provides conversational access to fleet data agent through a Foundry-hosted agent published to Microsoft Teams. This runs on an F8 Fabric capacity with VNet integration. 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T11:17:14+00:00

### Short excerpt (up to 300 words)

> page_type: sample languages: python **Ingests** live bus telemetry flowchart LR subgraph Fabric["Microsoft Before getting started, my

### README headings

- Fleet Ops Copilot
- What it does
- Architecture
- Deploy
- Prerequisites
- Step 1 — Configure
- Step 2 — Provision everything Fabric-side
- Step 3 — Lock the Fabric workspace to private-only access
- Step 4 — Deploy the Foundry hosted agent
- Step 5 — Deploy the Bot Service
- Step 6 — Publish to Microsoft Teams
- Step 7 — Start the Operations Agent (manual, one-time, portal-only)
- Step 8 — Validate end to end
- You're done
- Where to run these from
- Repo layout
- How it works
- Why the Foundry account has to be public while deploying and publishing
- Region choice matters — a lot
- Testing the agent directly
- `deploy_hosted_agent.py`: RBAC grant and the ACR fallback
- `publish_teams.py`: the deep link, and the delegated-token requirement
- Where scripts run from, in detail
- Operations Agent: why the definition can be reused indefinitely
- Delegated sign-in, generally
- Trademarks

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> page_type: sample languages: python

### Features and capabilities: What it does

> **Ingests** live bus telemetry

### Architecture and design: Architecture

> flowchart LR subgraph Fabric["Microsoft

### Technology and requirements: Prerequisites

> Before getting started, my

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Bicep | 129,702 |
| Python | 111,800 |
| PowerShell | 12,039 |
| Shell | 11,433 |
| Dockerfile | 621 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: azure-ai-projects, azure-identity, azure-keyvault-secrets, azure-kusto-data, openai, pydantic, pydantic-settings, python-dotenv, requests
- src/fleetops/foundry/hosted_agent/Dockerfile (capture: captured)
- src/fleetops/foundry/hosted_agent/requirements.txt (capture: captured) — dependency clues: agent-framework-foundry, agent-framework-foundry-hosting, azure-kusto-data, pydantic

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-01T09:51:15Z
- Last pushed: 2026-09-30T13:55:16Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/fleet-ops-copilot)
- [README](https://github.com/microsoft/fleet-ops-copilot/blob/master/README.md)
- [Issues](https://github.com/microsoft/fleet-ops-copilot/issues)
- [Releases](https://github.com/microsoft/fleet-ops-copilot/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
