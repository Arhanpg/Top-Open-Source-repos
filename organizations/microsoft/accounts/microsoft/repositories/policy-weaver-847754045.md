# microsoft/Policy-Weaver

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/Policy-Weaver](https://github.com/microsoft/Policy-Weaver)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/Policy-Weaver/blob/main/README.md)
- README blob SHA: 3c9813d8598d85e62e3b56aba58dc2d01be6368b
- README bytes captured: 33136
- README truncated at capture limit: False
- Repository ID: 847754045
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T00:15:41+00:00

### Short excerpt (up to 300 words)

> **Microsoft Fabric Support**: Direct Make sure your Python Before installing and running Newly created SQL analytics

### README headings

- Policy Weaver: synchronizes data access policies across platforms
- :rocket: Features
- Table of Contents
- :hammer_and_wrench: Installation
- :rocket: Getting Started
- :clipboard: General Prerequisites
- Notes on the *consumption* of the data
- 1. To enable Onelake Security for SQL analytics endpoint and direct lake mode (via SQL AEP), set the SQL analytics endpoint to *User's identity access mode*
- 2. Give every principal in a role Fabric access to the item - including groups
- :thread: Databricks specific setup
- Azure Databricks Configuration
- Update your Configuration file
- Run the Weaver!
- Verify enforcement
- :thread: Snowflake specific setup
- Snowflake Configuration
- Update your Configuration file
- Run the Weaver!
- :thread: Dataverse specific setup (Beta)
- Microsoft Dataverse Configuration
- Prerequisites
- 1. Register an App in Azure Entra ID
- 2. Create an Application User in Dataverse
- 3. Assign the Right Security Role
- 4. Verify the Environment URL
- What Policy Weaver reads from Dataverse
- Policy Mapping Modes
- Update your Configuration file
- Run the Weaver!
- :books: Config File values

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: :rocket: Features

> **Microsoft Fabric Support**: Direct

### Getting started and usage: :hammer_and_wrench: Installation

> Make sure your Python

### Technology and requirements: :clipboard: General Prerequisites

> Before installing and running

### Limitations and security: 1. To enable Onelake Security for SQL analytics endpoint and direct lake mode (via SQL AEP), set the SQL analytics endpoint to *User's identity access mode*

> Newly created SQL analytics

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 457,085 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: azure-identity, azure-storage-file-datalake, databricks-sdk, pydantic, python-dotenv, pyyaml, requests, ruff, snowflake-connector-python, sphinx
- docs/Makefile (capture: captured)
- docs/requirements.txt (capture: captured) — dependency clues: furo, sphinx

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 48
- Forks at capture: 16
- Last updated: 2026-11-03T21:22:56Z
- Last pushed: 2026-10-29T14:35:45Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/Policy-Weaver)
- [README](https://github.com/microsoft/Policy-Weaver/blob/main/README.md)
- [Issues](https://github.com/microsoft/Policy-Weaver/issues)
- [Releases](https://github.com/microsoft/Policy-Weaver/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
