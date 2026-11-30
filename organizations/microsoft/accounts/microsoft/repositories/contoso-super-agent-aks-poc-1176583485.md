# microsoft/contoso-super-agent-aks-poc

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/contoso-super-agent-aks-poc](https://github.com/microsoft/contoso-super-agent-aks-poc)
- Default branch: master
- README: [Open upstream README](https://github.com/microsoft/contoso-super-agent-aks-poc/blob/master/README.md)
- README blob SHA: 30a215d44fdaedc052d0d7d51d264812fdef944f
- README bytes captured: 39392
- README truncated at capture limit: False
- Repository ID: 1176583485
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

POC: M365 Custom Engine Agent communicating with an enterprise orchestrator on AKS

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-30T14:46:44+00:00

### Short excerpt (up to 300 words)

> **Contoso Customer** has built pip install -r requirements.txt ┌──────────────────────────────────────────────────────────┐ │ User (Teams pip install -r requirements.txt .env, env/.env.local, env/.env.dev.user, and

### README headings

- Contoso Super Agent — Azure Kubernetes Service (AKS) POC
- Table of Contents
- Overview
- Problem Statement
- Solution
- Requirements
- Functional Requirements
- Non-Functional Requirements
- Technical Prerequisites
- Architecture
- Two deployment contexts
- Repository Structure
- Prerequisites
- Local Tools
- VS Code Extensions
- Azure Resources
- M365 Account
- Component 1 — AKS API Service
- Local Development
- Step 1 — Configure Azure AI credentials
- Step 2 — Install and run
- Create and activate a virtual environment
- or: .venv\Scripts\activate        # Windows (PowerShell)
- Install dependencies
- Run with .env loaded
- Docker Build
- Prerequisites — Install Docker Desktop
- Build and Run
- Build image locally
- Run container — pass the .env file so the container gets the Azure credentials

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> **Contoso Customer** has built

### Getting started and usage: Install dependencies

> pip install -r requirements.txt

### Architecture and design: Architecture

> ┌──────────────────────────────────────────────────────────┐ │ User (Teams

### Technology and requirements: Install dependencies

> pip install -r requirements.txt

### Limitations and security: Security Notes

> .env, env/.env.local, env/.env.dev.user, and

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 4,155 |
| Bicep | 4,000 |
| TypeScript | 3,189 |
| Dockerfile | 299 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- aks-api/Dockerfile (capture: captured)
- aks-api/requirements.txt (capture: captured) — dependency clues: fastapi, openai, pydantic, uvicorn
- agent_m365_sdk/helloaiworld/package.json (capture: captured) — dependency clues: @azure/identity, @azure/openai, @microsoft/agents-hosting-express, @types/express, @types/node, env-cmd, nodemon, openai, shx, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Unknown
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-08-19T06:48:20Z
- Last pushed: 2026-06-05T17:27:08Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/contoso-super-agent-aks-poc)
- [README](https://github.com/microsoft/contoso-super-agent-aks-poc/blob/master/README.md)
- [Issues](https://github.com/microsoft/contoso-super-agent-aks-poc/issues)
- [Releases](https://github.com/microsoft/contoso-super-agent-aks-poc/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
