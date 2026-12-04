# microsoft/IF-PowerPoint-Generator

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/IF-PowerPoint-Generator](https://github.com/microsoft/IF-PowerPoint-Generator)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/IF-PowerPoint-Generator/blob/main/README.md)
- README blob SHA: afdcbe6872658b1dbc5a37f0da7f9a87060732d7
- README bytes captured: 13515
- README truncated at capture limit: False
- Repository ID: 1145660493
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A dynamic PowerPoint generator that will create a branded PowerPoint deck from dynamic data

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T09:42:45+00:00

### Short excerpt (up to 300 words)

> The PPT Generator Service pip install -r requirements.txt The service uses a Active Azure subscription with

### README headings

- PPT Generator Service
- Overview
- Features
- Core Capabilities
- Supported Visualizations
- Supported Data Types
- Architecture Overview
- Prerequisites
- Required Tools
- Azure Subscription Requirements
- Quick Start
- 1. Clone Repository
- 2. Deploy Infrastructure
- Make scripts executable
- Deploy all core stages (1-5)
- Make scripts executable
- Deploy all core stages (1-5)
- 3. Deploy Database Schema
- Get SQL Server details
- Deploy schema
- 4. Build and Deploy Applications
- Get resource details
- Login to ACR
- Build and push orchestrator
- Update Container App
- Deploy Function App
- 5. Upload Templates
- Upload PowerPoint template
- Metadata is auto-generated within 1 minute by timer function
- Project Structure

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> The PPT Generator Service

### Getting started and usage: Install dependencies

> pip install -r requirements.txt

### Architecture and design: Architecture Overview

> The service uses a

### Technology and requirements: Azure Subscription Requirements

> Active Azure subscription with

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 197,230 |
| HCL | 84,360 |
| Bicep | 82,373 |
| Shell | 62,606 |
| C# | 18,291 |
| TSQL | 11,832 |
| JavaScript | 11,114 |
| CSS | 7,955 |
| HTML | 5,055 |
| Dockerfile | 1,117 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- apps/api-functions/requirements.txt (capture: captured) — dependency clues: aiohttp, azure-cosmos, azure-functions, azure-identity, azure-servicebus, azure-storage-blob, openai, pydantic, pyodbc, python-dotenv, python-pptx
- apps/orchestrator/Dockerfile (capture: captured)
- apps/orchestrator/requirements.txt (capture: captured) — dependency clues: aiohttp, applicationinsights, azure-cosmos, azure-identity, azure-servicebus, azure-storage-blob, fastapi, httpx, kaleido, openai, opencensus-ext-azure, plotly, pydantic, pydantic-settings, python-dotenv, python-pptx, uvicorn
- apps/web/PptGenerator.Web.csproj (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Unknown
- Stars at capture: 7
- Forks at capture: 3
- Last updated: 2026-08-21T04:59:58Z
- Last pushed: 2026-06-02T21:15:29Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/IF-PowerPoint-Generator)
- [README](https://github.com/microsoft/IF-PowerPoint-Generator/blob/main/README.md)
- [Issues](https://github.com/microsoft/IF-PowerPoint-Generator/issues)
- [Releases](https://github.com/microsoft/IF-PowerPoint-Generator/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
