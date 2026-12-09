# aws-samples/sample-Hadoop-to-Spark-AgenticAI-Converter

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-Hadoop-to-Spark-AgenticAI-Converter](https://github.com/aws-samples/sample-Hadoop-to-Spark-AgenticAI-Converter)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-Hadoop-to-Spark-AgenticAI-Converter/blob/main/README.md)
- README blob SHA: de1dbc9c7279d0032e3ef0aac23e6a099fa9740f
- README bytes captured: 25698
- README truncated at capture limit: False
- Repository ID: 1456260973
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:21:15+00:00

### Short excerpt (up to 300 words)

> ┌─────────────────────────────────────────────────────────────────────────────┐ │ INPUT SOURCES **Python 3.10+** (3.10-3.12 for **Review is required.** Conversion

### README headings

- Hadoop to Spark SQL Converter
- Problem Statement
- Key Features
- Architecture
- Security Measures
- Prerequisites
- Quick Start
- 1. One-time setup: installs dependencies, pulls images, starts the Spark
- container, writes .kiro/settings/mcp.json and checks that every MCP server
- starts. Exits non-zero and lists what to fix if anything is not ready.
- 2. Activate virtual environment
- 3. Add your input files (everything you provide goes in input/)
- 4. Run conversion
- 5. View results (everything generated lands in output/)
- Input & Output Layout
- Backends
- Default (Kiro)
- Claude Code, using Claude models through Amazon Bedrock
- Execution Steps (Detailed)
- Step 1: Setup
- Step 2: Add Input Files
- HiveQL files
- OR Impala SQL files
- OR Control-M workflows
- OR on-prem Airflow DAGs (run with --source-type airflow)
- (Optional) DDL files for better schema inference in testing
- Step 3: Run Conversion
- HiveQL → Spark SQL
- Impala → Spark SQL
- Control-M → MWAA DAGs   (add --source-type airflow to convert input/mwaa/airflow/ instead)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> ┌─────────────────────────────────────────────────────────────────────────────┐ │ INPUT SOURCES

### Technology and requirements: Prerequisites

> **Python 3.10+** (3.10-3.12 for

### Limitations and security: Limitations

> **Review is required.** Conversion

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 597,705 |
| Shell | 30,706 |
| Jinja | 8,859 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: Jinja2, PyYAML, click, defusedxml, fastmcp, pydantic
- mwaa-converter/requirements.txt (capture: captured) — dependency clues: Jinja2, PyYAML, click, defusedxml, fastmcp, pydantic

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-13T07:42:30Z
- Last pushed: 2026-11-13T07:00:32Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-Hadoop-to-Spark-AgenticAI-Converter)
- [README](https://github.com/aws-samples/sample-Hadoop-to-Spark-AgenticAI-Converter/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-Hadoop-to-Spark-AgenticAI-Converter/issues)
- [Releases](https://github.com/aws-samples/sample-Hadoop-to-Spark-AgenticAI-Converter/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
