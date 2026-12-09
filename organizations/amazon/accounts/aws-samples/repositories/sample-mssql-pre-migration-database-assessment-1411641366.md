# aws-samples/sample-mssql-pre-migration-database-assessment

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-mssql-pre-migration-database-assessment](https://github.com/aws-samples/sample-mssql-pre-migration-database-assessment)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-mssql-pre-migration-database-assessment/blob/main/README.md)
- README blob SHA: 27cda734939ad986e909f442ce432131f41f4198
- README bytes captured: 10051
- README truncated at capture limit: False
- Repository ID: 1411641366
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:54:03+00:00

### Short excerpt (up to 300 words)

> The assessment follows a Windows Server 2016+ with All database connections enforce

### README headings

- MSSQL Pre-Migration Database Assessment
- Features
- Architecture
- What Data Is Collected
- Prerequisites
- Quick Start
- 1. Set environment variable
- 2. Navigate to the assessment folder
- 3. Edit ServerList.txt with your SQL Server instances
- Example entries:
- SRVDB001
- SRVDB002\SQL2016
- SRVDB003.corp.sql.com\SQL2017
- 4. Run assessment against all servers
- 5. Consolidate data from all instances. Step 5 generates a consolidated Excel file with all the collected data.
- 6. Load into assessment database (auto-creates if needed) [optional, Steps 6 and 7 just set up an MSSQL database and ingest that data into it. The data can stay in the customer's environment or come to the AWS side, whichever they prefer. There's no PII in it, only metadata.]
- 7. Generate reports [optional]
- Architecture
- What Data Is Collected
- Permissions
- Script Reference
- Security
- Documentation
- Limitations
- Contributing
- Support
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> The assessment follows a

### Technology and requirements: Prerequisites

> Windows Server 2016+ with

### Limitations and security: Security

> All database connections enforce

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| PowerShell | 162,165 |
| TSQL | 155,185 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: mkdocs, mkdocs-material

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-12T09:47:28Z
- Last pushed: 2026-10-12T09:47:23Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-mssql-pre-migration-database-assessment)
- [README](https://github.com/aws-samples/sample-mssql-pre-migration-database-assessment/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-mssql-pre-migration-database-assessment/issues)
- [Releases](https://github.com/aws-samples/sample-mssql-pre-migration-database-assessment/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
