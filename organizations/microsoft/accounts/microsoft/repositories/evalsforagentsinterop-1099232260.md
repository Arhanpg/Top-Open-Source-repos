# microsoft/EvalsforAgentsInterop

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/EvalsforAgentsInterop](https://github.com/microsoft/EvalsforAgentsInterop)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/EvalsforAgentsInterop/blob/main/README.md)
- README blob SHA: b45f058fefba79ec07e52662cec3447330d3da02
- README bytes captured: 10693
- README truncated at capture limit: False
- Repository ID: 1099232260
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Redefine agentic evaluation in enterprise AI. By simulating realistic scenarios, these evals enables rigorous, multi-dimensional assessment of LLM-powered productivity agents.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T21:39:31+00:00

### Short excerpt (up to 300 words)

> **Optional: Create a virtual Evals for Agent Interop Azure OpenAI API credentials See SECURITY.md for security

### README headings

- Evals for Agent Interop
- 🏗️ Architecture
- 1. **API (Backend)** - Port 8000
- 2. **Agent** - Port 8001
- 3. **Webapp (Frontend)** - Port 5000
- ☁️ Azure Infrastructure Setup
- Deploy Azure Resources
- Deploy infrastructure (Bash)
- Or using PowerShell (Windows)
- Or manually with Azure CLI
- Infrastructure Files
- 🚀 Local Development
- Prerequisites
- 1. Configure Environment Variables
- Copy the example environment file
- Edit .env with your Azure credentials
- 2. Install Dependencies
- Create virtual environment
- Activate virtual environment (Linux/macOS)
- Activate virtual environment (Windows)
- 3. Load Sample Data (Optional)
- 4. Run Services Locally
- Option A: Run Locally Without Docker
- Option B: Run with Docker
- Start all services
- Rebuild specific service after code changes
- View logs for a specific service
- Stop all services
- 5. Access the Application
- 📁 Project Structure

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 2. Install Dependencies

> **Optional: Create a virtual

### Architecture and design: 🏗️ Architecture

> Evals for Agent Interop

### Technology and requirements: Prerequisites

> Azure OpenAI API credentials

### Limitations and security: 🔐 Security

> See SECURITY.md for security

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 416,284 |
| Python | 266,954 |
| CSS | 27,532 |
| PowerShell | 8,690 |
| Shell | 6,030 |
| Bicep | 5,845 |
| JavaScript | 4,341 |
| HTML | 687 |
| Dockerfile | 428 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- src/agents/requirements.txt (capture: captured) — dependency clues: azure-identity, fastapi, mcp, openai, pydantic, python-dotenv, uvicorn
- src/api/requirements.txt (capture: captured) — dependency clues: azure-ai-agents, azure-ai-inference, azure-ai-projects, azure-cosmos, azure-identity, azure-storage-blob, fastapi, fastmcp, httpx, langchain-core, langchain-openai, langgraph, langgraph-checkpoint, langgraph-prebuilt, langgraph-sdk, openai, pydantic, pydantic-settings, python-dotenv, requests
- src/webapp/package.json (capture: captured) — dependency clues: @eslint/js, @fluentui/react-components, @fluentui/react-icons, @github/spark, @heroicons/react, @hookform/resolvers, @monaco-editor/react, @octokit/core, @phosphor-icons/react, @radix-ui/colors, @radix-ui/react-accordion, @radix-ui/react-alert-dialog, @radix-ui/react-aspect-ratio, @radix-ui/react-avatar, @radix-ui/react-checkbox, @radix-ui/react-collapsible, @radix-ui/react-context-menu, @radix-ui/react-dialog, @radix-ui/react-dropdown-menu, @radix-ui/react-hover-card

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 40
- Forks at capture: 5
- Last updated: 2026-08-25T00:59:39Z
- Last pushed: 2026-11-01T15:00:45Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/EvalsforAgentsInterop)
- [README](https://github.com/microsoft/EvalsforAgentsInterop/blob/main/README.md)
- [Issues](https://github.com/microsoft/EvalsforAgentsInterop/issues)
- [Releases](https://github.com/microsoft/EvalsforAgentsInterop/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
