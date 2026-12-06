# microsoft/PowerPlatform-DataverseClient-Python

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/PowerPlatform-DataverseClient-Python](https://github.com/microsoft/PowerPlatform-DataverseClient-Python)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/PowerPlatform-DataverseClient-Python/blob/main/README.md)
- README blob SHA: 7555912506bb5dd05a9074e77956aa6eb28e7715
- README bytes captured: 18103
- README truncated at capture limit: False
- Repository ID: 1042273116
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Official Python SDK for Microsoft Dataverse, providing secure access to Dataverse data, metadata, operations, and platform capabilities for applications, automation, and AI agents.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T01:24:53+00:00

### Short excerpt (up to 300 words)

> **CRUD & bulk** — pip install PowerPlatform-Dataverse-Client The When contributing new features Python 3.10 or later

### README headings

- PowerPlatform Dataverse Client for Python
- Table of contents
- Key features
- Getting started
- Prerequisites
- Install
- Authenticate
- Local development: opens a browser to sign in
- Production (unattended) alternatives:
- from azure.identity import ClientSecretCredential, CertificateCredential
- credential = ClientSecretCredential(tenant_id, client_id, client_secret)
- credential = CertificateCredential(tenant_id, client_id, cert_path)
- Usage
- Create, read, update, delete
- Query records
- Define and evolve schema
- Create a custom table with typed columns
- Add a column to an existing table
- Add a lookup column -- a 1:N relationship from Task to Project
- Create columns with constraints -- pass a dict spec instead of a bare type.
- Keys: max_length, min_value, max_value, precision, format, required, display_name.
- Update an existing column's constraints (same override keys as create).
- Read a column (or all columns) with typed fields in one request (typed=True).
- Work in bulk
- Create many in one request -- returns a list of GUID strings
- Apply the same change to every record, then delete them all
- Upsert by alternate key (create if missing, update if present)
- Upload files and group requests
- Use the async client
- Handle errors

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Key features

> **CRUD & bulk** —

### Getting started and usage: Install

> pip install PowerPlatform-Dataverse-Client The

### Architecture and design: API Design Guidelines

> When contributing new features

### Technology and requirements: Prerequisites

> Python 3.10 or later

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 2,060,427 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: aiohttp, azure-core, azure-identity, black, isort, libcst, mypy, pandas, pytest, pytest-asyncio, pytest-cov, requests, ruff

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 63
- Forks at capture: 25
- Last updated: 2026-11-06T22:28:44Z
- Last pushed: 2026-11-24T20:24:01Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/PowerPlatform-DataverseClient-Python)
- [README](https://github.com/microsoft/PowerPlatform-DataverseClient-Python/blob/main/README.md)
- [Issues](https://github.com/microsoft/PowerPlatform-DataverseClient-Python/issues)
- [Releases](https://github.com/microsoft/PowerPlatform-DataverseClient-Python/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
