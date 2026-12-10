# aws-samples/sample-oracletools

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-oracletools](https://github.com/aws-samples/sample-oracletools)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-oracletools/blob/main/README.md)
- README blob SHA: eab4fdaead55198fcc385fb70e83cb0ceb4a913f
- README bytes captured: 22352
- README truncated at capture limit: False
- Repository ID: 1446416302
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Collect Oracle Database inventory and performance data (AWR, STATSPACK or non-AWR) for AWS rightsizing.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:53:49+00:00

### Short excerpt (up to 300 words)

> sqlplus oratools@//dbhost02.example.com:1521/ORCLSE2 @collect_statspack.sql A supported Oracle Database See CONTRIBUTING for more

### README headings

- oracletools
- What it collects
- Supported versions
- Requirements
- Scenario 1 – collect with SQL*Plus, process with Python
- Scenario 2 – collect and process with Python
- Outputs
- Key data points for performance sizing
- MAT input file (`--mat`)
- DBC input file (`--dbc`)
- Combining several runs
- How to read the metrics
- RAC
- Repository layout
- Troubleshooting
- Development
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: STATSPACK mode (no Diagnostics Pack; STATSPACK installed; up to 30 days)

> sqlplus oratools@//dbhost02.example.com:1521/ORCLSE2 @collect_statspack.sql

### Technology and requirements: Requirements

> A supported Oracle Database

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 109,848 |
| PLSQL | 4,574 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: cryptography, oracledb

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-05T11:18:38Z
- Last pushed: 2026-11-05T02:38:10Z
- Topics: aws, oracle, sizing

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-oracletools)
- [README](https://github.com/aws-samples/sample-oracletools/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-oracletools/issues)
- [Releases](https://github.com/aws-samples/sample-oracletools/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
