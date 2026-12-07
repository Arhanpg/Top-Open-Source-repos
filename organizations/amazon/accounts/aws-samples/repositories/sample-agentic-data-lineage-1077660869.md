# aws-samples/sample-agentic-data-lineage

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-data-lineage](https://github.com/aws-samples/sample-agentic-data-lineage)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-data-lineage/blob/main/README.md)
- README blob SHA: f6aaa219adbe5157befe0f6cb714f6a8eb19cca1
- README bytes captured: 9741
- README truncated at capture limit: False
- Repository ID: 1077660869
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:05:59+00:00

### Short excerpt (up to 300 words)

> This repository contains a pip install -e . pip install -e . This project implements comprehensive

### README headings

- Sample Agentic Data Lineage
- 🏗️ Project Overview
- 📁 Project Structure
- 🚀 Quick Start
- 1. Environment Setup
- Install Python dependencies
- Or use uv (recommended)
- 2. Installation Order & Setup
- Step 1: Marquez MCP Server Preparation
- Prepare Marquez MCP server and build Docker image
- Follow marquez-mcp/README.md for MCP server setup and image building
- Step 2: Marquez Agents Preparation
- Prepare intelligent lineage analysis agents and build Docker image
- Follow marquez-agents/README.md for agent setup and image building
- Step 3: Core Infrastructure Setup
- Deploy lakehouse-core infrastructure
- Follow lakehouse-core/README.md for detailed setup
- Step 4: Glue OpenLineage Integration
- Deploy Glue OpenLineage infrastructure
- Follow glue-openlineage/README.md for detailed setup
- Step 5: Manual Glue Database & Job Setup
- Step 6: External Table Mapping
- Set up automated external table creation
- Follow setup instructions to map Glue tables to Redshift
- Step 7: dbt Project Execution
- Run dbt transformations with lineage tracking
- Execute dbt models to generate column-level lineage
- Individual Project Documentation
- 🎯 Key Features
- Data Lineage Tracking

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: 🏗️ Project Overview

> This repository contains a

### Getting started and usage: Install Python dependencies

> pip install -e .

### Technology and requirements: Install Python dependencies

> pip install -e .

### Limitations and security: 🔒 Security

> This project implements comprehensive

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 287,801 |
| HCL | 90,577 |
| Shell | 13,051 |
| Dockerfile | 2,241 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: certifi, detect-secrets, pre-commit
- dbt-redshift-openlineage/pyproject.toml (capture: captured) — dependency clues: dbt-colibri, dbt-core, dbt-redshift, pyyaml, requests
- glue-openlineage/pyproject.toml (capture: captured) — dependency clues: pre-commit
- lakehouse-core/pyproject.toml (capture: captured) — dependency clues: boto3, matplotlib, pandas, pre-commit, seaborn
- marquez-agents/Dockerfile (capture: captured)
- marquez-agents/pyproject.toml (capture: captured) — dependency clues: black, boto3, dynaconf, mcp, psycopg2-binary, pydantic, pytest, pytest-asyncio, pytest-mock, pytz, requests, ruff, strands-agents, streamlit

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 21
- Forks at capture: 3
- Last updated: 2026-11-27T10:37:03Z
- Last pushed: 2025-10-22T12:57:29Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-data-lineage)
- [README](https://github.com/aws-samples/sample-agentic-data-lineage/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-data-lineage/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-data-lineage/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
