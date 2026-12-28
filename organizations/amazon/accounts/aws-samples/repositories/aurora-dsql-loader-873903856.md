# aws-samples/aurora-dsql-loader

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aurora-dsql-loader](https://github.com/aws-samples/aurora-dsql-loader)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aurora-dsql-loader/blob/main/README.md)
- README blob SHA: 78f77209029456f0aefd0944596816bb469f09f8
- README bytes captured: 17874
- README truncated at capture limit: False
- Repository ID: 873903856
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-28T01:17:09+00:00

### Short excerpt (up to 300 words)

> **Download pre-built binary:** Latest **Rust**: 1.94.1 or later

### README headings

- Aurora DSQL Data Loader
- Contents
- Commands
- Quick Start
- 1. Install
- Install Rust (if needed)
- Clone and install
- 2. Configure AWS credentials
- or
- 3. Load data
- Examples
- Load CSV, TSV, or Parquet
- Load from a pg_dump file
- 1. Generate the dump on the source PG side:
- 2. Load. The target table must already exist with a compatible schema.
- Driving multi-table loads with shell:
- Migrate a full pg_dump into DSQL
- 1. Generate a FULL dump (no --data-only) so the DDL is included.
- 2. Migrate. Schema and data land in DSQL automatically.
- Migrate from another DSQL cluster
- 1. Export the source cluster.
- 2. (Optional) edit dsql.sql — change a column type, add a constraint, etc.
- 3. Migrate it into the destination cluster.
- CSV/TSV header behavior
- Resuming Failed Loads
- Initial load (note the Job ID in output)
- Resume after failure
- Atomic Loads (all-or-nothing)
- Verification
- Performance Tuning

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Install

> **Download pre-built binary:** Latest

### Technology and requirements: Requirements

> **Rust**: 1.94.1 or later

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 881,498 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Cargo.toml (capture: captured) — dependency clues: anyhow, arrow, async-stream, async-trait, aurora-dsql-sqlx-connector, aws-config, aws-credential-types, aws-sdk-dsql, aws-sdk-s3, aws-types, bytes, chrono, clap, csv, derive_builder, dsql-lint, either, futures, hex, indicatif

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 9
- Forks at capture: 6
- Last updated: 2026-10-14T20:52:13Z
- Last pushed: 2026-12-25T17:23:20Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aurora-dsql-loader)
- [README](https://github.com/aws-samples/aurora-dsql-loader/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aurora-dsql-loader/issues)
- [Releases](https://github.com/aws-samples/aurora-dsql-loader/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
