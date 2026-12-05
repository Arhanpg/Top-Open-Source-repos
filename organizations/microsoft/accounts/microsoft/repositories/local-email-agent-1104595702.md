# microsoft/local-email-agent

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/local-email-agent](https://github.com/microsoft/local-email-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/local-email-agent/blob/main/README.md)
- README blob SHA: ff3953a152ffd3062190bc1a054204e5dff9c1c5
- README bytes captured: 8334
- README truncated at capture limit: False
- Repository ID: 1104595702
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Local email agent using Python, Foundry Local, MCP and LangChain

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T23:35:54+00:00

### Short excerpt (up to 300 words)

> This project demonstrates how pip install -r email_agent/requirements.txt The agent uses a 1. **Python 3.11+** 2.

### README headings

- Local Email Agent
- Overview
- 🌱 Quick Start
- Prerequisites
- Setup
- Create virtual environment
- Install Python packages
- Install Microsoft 365 MCP Server
- Login to the M365 account you want to use
- Install frontend dependencies
- Start Docker container
- Wait ~10 seconds for PostgreSQL to initialize
- Enable pgvector extension
- Verify
- Copy local env template
- Import last 3 months of emails from Outlook
- Terminal 1: Start the FastAPI backend
- Terminal 2: Start the Next.js frontend
- 🎯 Features
- Agent Inbox UI
- Intelligent Email & Calendar Management
- Human-in-the-Loop (HITL)
- 🏗️ Architecture
- Sub-Agent Architecture
- Phi-4 Structured Output
- 📊 How It Works
- Email Import & Storage
- Agent Flow
- 🛠️ Key Components
- 🐛 Troubleshooting

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This project demonstrates how

### Getting started and usage: Install Python packages

> pip install -r email_agent/requirements.txt

### Architecture and design: Sub-Agent Architecture

> The agent uses a

### Technology and requirements: Prerequisites

> 1. **Python 3.11+** 2.

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 164,054 |
| TypeScript | 50,259 |
| Shell | 2,269 |
| JavaScript | 868 |
| CSS | 647 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- email_agent/requirements.txt (capture: captured) — dependency clues: azure-identity, fastapi, foundry-local-sdk, html2text, langchain, langchain-azure-ai, langchain-azure-postgresql, langchain-azure-storage, langchain-core, langchain-mcp-adapters, langchain-openai, langgraph, langgraph-cli, langsmith, pgvector, psycopg, pydantic, python-dotenv, rich, uvicorn
- email_agent/frontend/package.json (capture: captured) — dependency clues: @types/node, @types/react, @types/react-dom, autoprefixer, clsx, lucide-react, next, postcss, react, react-dom, tailwind-merge, tailwindcss, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 23
- Forks at capture: 8
- Last updated: 2026-10-31T18:11:12Z
- Last pushed: 2026-01-31T03:15:11Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/local-email-agent)
- [README](https://github.com/microsoft/local-email-agent/blob/main/README.md)
- [Issues](https://github.com/microsoft/local-email-agent/issues)
- [Releases](https://github.com/microsoft/local-email-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
