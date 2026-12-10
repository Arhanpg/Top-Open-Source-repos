# aws-samples/sample-rds-aurora-postgres-dba-toolkit

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-rds-aurora-postgres-dba-toolkit](https://github.com/aws-samples/sample-rds-aurora-postgres-dba-toolkit)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-rds-aurora-postgres-dba-toolkit/blob/main/README.md)
- README blob SHA: 8c03a06630fc80f5fb8d356f8fd505d70d3c6854
- README bytes captured: 3762
- README truncated at capture limit: False
- Repository ID: 1051344080
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

PostgreSQL DBA toolkit for Amazon RDS and Aurora PostgreSQL — health check, pre-upgrade validation, and diagnostic scripts

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:56:47+00:00

### Short excerpt (up to 300 words)

> Scripts execute **read-only** queries

### README headings

- Amazon RDS & Aurora PostgreSQL DBA Toolkit
- Tools
- 1. PostgreSQL Health Check (`health-check/`)
- 1. Copy script to an EC2 instance with psql and AWS CLI configured
- 2. Make executable
- 3. Run the script
- 4. Follow the prompts:
- - Enter RDS/Aurora endpoint
- - Enter port (default 5432)
- - Enter database name
- - Enter master username and password
- - Enter company name (no spaces)
- 5. Output: CompanyName_InstanceName_report_MM-DD-YY.html
- 2. Pre-Upgrade Check (`pre-upgrade-check/`)
- Supported Engines
- Security Considerations
- Related Tools
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Security Considerations

> Scripts execute **read-only** queries

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 121,002 |
| HTML | 87,281 |
| Python | 61,118 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- postgres-mcp-server/requirements.txt (capture: captured) — dependency clues: boto3, fastmcp, pg8000

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 2
- Last updated: 2026-10-14T21:46:12Z
- Last pushed: 2026-11-12T20:27:00Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-rds-aurora-postgres-dba-toolkit)
- [README](https://github.com/aws-samples/sample-rds-aurora-postgres-dba-toolkit/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-rds-aurora-postgres-dba-toolkit/issues)
- [Releases](https://github.com/aws-samples/sample-rds-aurora-postgres-dba-toolkit/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
