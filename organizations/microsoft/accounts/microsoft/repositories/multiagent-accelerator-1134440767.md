# microsoft/MultiAgent-Accelerator

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/MultiAgent-Accelerator](https://github.com/microsoft/MultiAgent-Accelerator)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/MultiAgent-Accelerator/blob/main/README.md)
- README blob SHA: 3aef18e931e00a789b9108f9e9e3a6c925ede5be
- README bytes captured: 14676
- README truncated at capture limit: False
- Repository ID: 1134440767
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

The Multi-Agent Solution Accelerator is an AI-driven system that manages a group of AI agents to accomplish tasks based on user input. agents running on Azure and outside Azure, it provides a reference architecture.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T13:24:11+00:00

### Short excerpt (up to 300 words)

> ┌─────────────────────┐ │ Streamlit UI Azure subscription Azure CLI **Managed Identity**: All Azure

### README headings

- Multi-Agent System with Microsoft Agent Framework on AKS or ACA
- 🏗️ Architecture
- Components
- Protocol Support
- 📁 Project Structure
- 🚀 Key Technologies
- ✨ Features
- Orchestrator
- Travel Agent (AKS or ACA)
- Food Ordering Agents (GCP Cloud Run)
- Streamlit Web UI (AKS or ACA)
- MCP Servers (AKS or ACA)
- 🔧 Prerequisites
- 📦 Quick Start
- 1. Deploy Infrastructure
- Login to Azure
- Deploy infrastructure
- 2. Deploy to AKS
- Option A: GitHub Actions (Recommended) 🚀
- Create service principal with federated credentials
- See .github/DEPLOYMENT_QUICKSTART.md for complete script
- Add GitHub Secrets (Settings → Secrets):
- - AZURE_CLIENT_ID
- - AZURE_TENANT_ID
- - AZURE_SUBSCRIPTION_ID
- Push to main branch → auto-deploys!
- Option B: Manual Deployment
- Build and deploy all services
- 🧪 Testing
- Test the Complete System

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: 🏗️ Architecture

> ┌─────────────────────┐ │ Streamlit UI

### Technology and requirements: 🔧 Prerequisites

> Azure subscription Azure CLI

### Limitations and security: 🔐 Security

> **Managed Identity**: All Azure

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 111,120 |
| Bicep | 71,532 |
| Shell | 59,425 |
| Dockerfile | 2,313 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- web_ui/Dockerfile (capture: captured)
- web_ui/requirements.txt (capture: captured) — dependency clues: requests, streamlit
- agents/orchestrator/Dockerfile (capture: captured)
- agents/orchestrator/requirements.txt (capture: captured) — dependency clues: aiohttp, azure-identity, azure-servicebus, fastapi, httpx, pydantic, python-dotenv, uvicorn
- agents/travel_agent/Dockerfile (capture: captured)
- agents/travel_agent/requirements.txt (capture: captured) — dependency clues: agent-framework, azure-identity, fastapi, pydantic, python-dotenv, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 8
- Forks at capture: 5
- Last updated: 2026-09-25T19:23:14Z
- Last pushed: 2026-10-28T05:46:52Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/MultiAgent-Accelerator)
- [README](https://github.com/microsoft/MultiAgent-Accelerator/blob/main/README.md)
- [Issues](https://github.com/microsoft/MultiAgent-Accelerator/issues)
- [Releases](https://github.com/microsoft/MultiAgent-Accelerator/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
