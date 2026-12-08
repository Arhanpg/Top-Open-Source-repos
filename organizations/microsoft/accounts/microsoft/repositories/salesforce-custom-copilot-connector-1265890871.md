# microsoft/Salesforce-Custom-Copilot-Connector

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/Salesforce-Custom-Copilot-Connector](https://github.com/microsoft/Salesforce-Custom-Copilot-Connector)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/Salesforce-Custom-Copilot-Connector/blob/main/README.md)
- README blob SHA: dd9d35f1a9c79862a6811112362b94f6d85bdad7
- README bytes captured: 38660
- README truncated at capture limit: False
- Repository ID: 1265890871
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Production-tested template for building Microsoft 365 Copilot custom connectors for Salesforce CRM - covers standard + custom objects and fields with all permission models enabled

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T04:39:05+00:00

### Short excerpt (up to 300 words)

> **Multi-object sync** — Accounts, az login pip install -r requirements.txt This connector is a

### README headings

- Salesforce CRM Custom Connector for Microsoft Graph
- Table of Contents
- Features
- Project Structure
- Prerequisites
- 1. Python 3.10+
- 2. Salesforce Connected App
- 3. Microsoft Entra ID (Azure AD) App Registration
- 4. Azure CLI (optional, for authentication)
- Install Azure CLI: https://learn.microsoft.com/en-us/cli/azure/install-azure-cli
- Installation
- Clone the repository
- Install dependencies
- Configuration
- 1. Create environment files
- Local environment configuration
- Built-in environment variables
- Salesforce Configuration
- Set SECRET_SALESFORCE_CLIENT_SECRET in env/.env.local.user
- Azure AD App Configuration
- Set SECRET_AAD_APP_CLIENT_SECRET in env/.env.local.user
- Graph API settings
- Connection provisioning timeout and retry interval (seconds)
- Schema provisioning retry interval (seconds)
- Salesforce SOQL LIMIT clause.
- Set to 0 (recommended for production) to let Salesforce paginate the full result
- set automatically at 2000 records/page via nextRecordsUrl — no artificial cap.
- Set to a small positive number (e.g. 5) only for local dev/debug runs.
- Max IDs in a single SOQL IN clause
- Max depth when following ControlledByParent ACL chains

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **Multi-object sync** — Accounts,

### Getting started and usage: Install Azure CLI: https://learn.microsoft.com/en-us/cli/azure/install-azure-cli

> az login

### Technology and requirements: Install dependencies

> pip install -r requirements.txt

### Limitations and security: Known Limitations

> This connector is a

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 922,645 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: azure-core, azure-identity, pytest, pytest-asyncio, python-dotenv, requests, rich

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 2
- Forks at capture: 7
- Last updated: 2026-09-16T02:41:36Z
- Last pushed: 2026-08-24T02:25:02Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/Salesforce-Custom-Copilot-Connector)
- [README](https://github.com/microsoft/Salesforce-Custom-Copilot-Connector/blob/main/README.md)
- [Issues](https://github.com/microsoft/Salesforce-Custom-Copilot-Connector/issues)
- [Releases](https://github.com/microsoft/Salesforce-Custom-Copilot-Connector/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
