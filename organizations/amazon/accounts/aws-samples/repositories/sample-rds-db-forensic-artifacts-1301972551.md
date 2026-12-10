# aws-samples/sample-rds-db-forensic-artifacts

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-rds-db-forensic-artifacts](https://github.com/aws-samples/sample-rds-db-forensic-artifacts)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-rds-db-forensic-artifacts/blob/main/README.md)
- README blob SHA: ac7dde49b1cb60a73bce19a9c9e60d736a2141a8
- README bytes captured: 2417
- README truncated at capture limit: False
- Repository ID: 1301972551
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This demonstrates a serverless solution using AWS Lambda and Amazon EventBridge to continuously capture point-in-time forensic artifacts from RDS/Aurora databases (process lists, engine stats, db session level details etc.,) and store them in S3. These artifacts create a time-series record that AI (Kiro) tools can analyze with the deeper diagnostic

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:58:47+00:00

### Short excerpt (up to 300 words)

> EventBridge/API → Main Lambda

### README headings

- RDS Forensic Artifacts
- Components
- Documentation
- Architecture
- Supported Engines
- Quick Start
- Build and push Lambda container
- Deploy infrastructure
- Run a scan
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> EventBridge/API → Main Lambda

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TSQL | 32,516 |
| Python | 20,515 |
| JavaScript | 8,870 |
| Shell | 4,584 |
| Dockerfile | 539 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- lambda-container/Dockerfile (capture: captured)
- lambda-container/requirements.txt (capture: captured) — dependency clues: boto3, ibm_db, oracledb, psycopg2-binary, pymongo, pymssql, pymysql

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 2
- Forks at capture: 2
- Last updated: 2026-12-03T01:56:32Z
- Last pushed: 2026-07-15T19:34:27Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-rds-db-forensic-artifacts)
- [README](https://github.com/aws-samples/sample-rds-db-forensic-artifacts/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-rds-db-forensic-artifacts/issues)
- [Releases](https://github.com/aws-samples/sample-rds-db-forensic-artifacts/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
