# microsoft/mssql-python

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/mssql-python](https://github.com/microsoft/mssql-python)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/mssql-python/blob/main/README.md)
- README blob SHA: d93cd236159aea52c5d10bb9059b2b1408227b03
- README bytes captured: 67307
- README truncated at capture limit: False
- Repository ID: 921684538
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Microsoft Python Driver for SQL Server

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T09:31:42+00:00

### Short excerpt (up to 300 words)

> The driver offers a The pip commands below Windows, MacOS and Linux

### README headings

- Microsoft Python Driver for SQL Server
- Installation
- For Mac, OpenSSL is a pre-requisite - skip if already present
- For Alpine
- For Debian/Ubuntu
- For RHEL
- For SUSE
- For SUSE/openSUSE
- For Azure Linux
- Windows x64, macOS, and Linux
- Windows ARM64
- Key Features
- Supported Platforms
- Support for Microsoft Entra ID Authentication
- Asynchronous Entra ID authentication (preview)
- Connection Pooling
- DBAPI v2.0 Compliance
- Error classification with SQLSTATE and native error numbers
- Enhanced Pythonic Features
- Text encoding
- Cursor size and native buffer limits
- Native JSON (preview)
- JSON procedure output parameters
- dbo.UpdateDocument: @result JSON OUTPUT, @document JSON OUTPUT
- Existing internal async cursor, compatible core, and JSON-capable server:
- Native vector values
- dbo.EchoEmbedding: @input VECTOR(3), @output VECTOR(3) OUTPUT,
- @inout VECTOR(3) OUTPUT
- dbo.Embeddings already exists: (id INT, embedding VECTOR(3, FLOAT16)).
- Use a separate source connection and an existing destination table.

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Enhanced Pythonic Features

> The driver offers a

### Getting started and usage: Installation

> The pip commands below

### Technology and requirements: Supported Platforms

> Windows, MacOS and Linux

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 5,239,937 |
| C++ | 881,592 |
| Shell | 39,460 |
| CMake | 20,460 |
| Batchfile | 14,697 |
| PowerShell | 5,717 |
| Dockerfile | 1,727 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- requirements.txt (capture: captured) — dependency clues: PyYAML, autopep8, azure-identity, black, coverage, cpplint, flake8, mypy, polars, psutil, pyarrow, pyarrow-stubs, pybind11, pylint, pyperf, pytest, pytest-asyncio, pytest-cov, pytest-rerunfailures, setuptools
- setup.py (capture: captured)
- .devcontainer/Dockerfile (capture: captured)
- mssql_python/pybind/CMakeLists.txt (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: NOASSERTION
- Stars at capture: 485
- Forks at capture: 67
- Last updated: 2026-12-05T23:51:42Z
- Last pushed: 2026-12-04T08:09:22Z
- Topics: microsoft, microsoft-sql-server, python, sql-server

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/mssql-python)
- [README](https://github.com/microsoft/mssql-python/blob/main/README.md)
- [Issues](https://github.com/microsoft/mssql-python/issues)
- [Releases](https://github.com/microsoft/mssql-python/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
