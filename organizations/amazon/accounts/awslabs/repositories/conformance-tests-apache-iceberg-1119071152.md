# awslabs/conformance-tests-apache-iceberg

- Company: Amazon
- GitHub account: [https://github.com/awslabs](https://github.com/awslabs)
- Mapping status: official-directory-listed
- Repository: [awslabs/conformance-tests-apache-iceberg](https://github.com/awslabs/conformance-tests-apache-iceberg)
- Default branch: main
- README: [Open upstream README](https://github.com/awslabs/conformance-tests-apache-iceberg/blob/main/README.md)
- README blob SHA: df1cf6616fab34232c6f97baeeb442a712efaa9c
- README bytes captured: 21791
- README truncated at capture limit: False
- Repository ID: 1119071152
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Generate Apache Iceberg tables and run orchestrated test workflows against them using various query engines.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-29T14:32:38+00:00

### Short excerpt (up to 300 words)

> See INSTALL.md for setup The project uses an Python 3.12+ Java 21–23, **Types Spark cannot express**:

### README headings

- Conformance Tests for Apache Iceberg
- Installation
- Usage
- Activate the virtual environment created by ./setup.sh
- Generate simple tables with PySpark
- Generate all tables with PyIceberg (parallel) - excludes partitioned tables
- Generate partitioned tables with PySpark (minimal set)
- Generate evolution tables with PySpark (comprehensive evolution testing)
- Generate a reproducible random subset of evolution tables
- Generate tables in S3 Tables bucket (deletes existing tables first)
- Generate single table
- Generate minimal set with PySpark
- Validate what was generated
- Delete all tables in warehouse
- Delete all tables with parallel workers (faster)
- Deactivate virtual environment when done
- Commands
- validate
- Validate tables with parallel workers
- Validate the minimal set (must match the flags used to generate)
- build-shapes
- Build the first 10 configs
- Build one config by ID
- Build a nested-type column directly
- Workflows
- Generate a table first
- Run a workflow against it
- Dry-run to see what would execute
- Workflow YAML format
- Requirements

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Installation

> See INSTALL.md for setup

### Architecture and design: Architecture

> The project uses an

### Technology and requirements: Requirements

> Python 3.12+ Java 21–23,

### Limitations and security: Known Limitations

> **Types Spark cannot express**:

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 695,789 |
| Shell | 3,171 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: black, boto3, duckdb, flake8, polars, pyarrow, pyiceberg, pyspark, pytest, pytz, pyyaml, sqlalchemy

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-11-26T12:32:35Z
- Last pushed: 2026-11-24T22:00:58Z
- Topics: apache-iceberg, compaction, open-table-format, testing

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/awslabs/conformance-tests-apache-iceberg)
- [README](https://github.com/awslabs/conformance-tests-apache-iceberg/blob/main/README.md)
- [Issues](https://github.com/awslabs/conformance-tests-apache-iceberg/issues)
- [Releases](https://github.com/awslabs/conformance-tests-apache-iceberg/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
