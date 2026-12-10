# aws-samples/sample-ransomware-recovery-drills-for-amazon-rds-and-aurora

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ransomware-recovery-drills-for-amazon-rds-and-aurora](https://github.com/aws-samples/sample-ransomware-recovery-drills-for-amazon-rds-and-aurora)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ransomware-recovery-drills-for-amazon-rds-and-aurora/blob/main/README.md)
- README blob SHA: 24cd562452742d209db052c261155ed5f5b36ef4
- README bytes captured: 20098
- README truncated at capture limit: False
- Repository ID: 1482986804
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Rehearse recovery from ransomware-style attacks on Amazon RDS for MariaDB and Amazon Aurora MySQL (Backtrack, delayed replica, PITR) and measure recovery times. Sample code, non-production.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:53:11+00:00

### Short excerpt (up to 300 words)

> python 04_drill_mariadb_pitr_snapshot_frequency.py $COMMON --target-gb Every script requires --expected-account Operator workstation (Python + An AWS account you See docs/threat-model.md for the

### README headings

- Ransomware recovery drills for Amazon RDS for MariaDB and Amazon Aurora MySQL
- Use case
- The drills
- Architecture
- Prerequisites
- IAM permissions
- Quick start
- Once per account, by an administrator:
- As the operator:
- Optional, the longest and most expensive drill (about 7.5 hours with these defaults):
- What the timelines contain
- Example results
- Costs
- Cleanup
- Security considerations
- Limitations
- Testing
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Optional, the longest and most expensive drill (about 7.5 hours with these defaults):

> python 04_drill_mariadb_pitr_snapshot_frequency.py $COMMON --target-gb

### Getting started and usage: Quick start

> Every script requires --expected-account

### Architecture and design: Architecture

> Operator workstation (Python +

### Technology and requirements: Prerequisites

> An AWS account you

### Limitations and security: Security considerations

> See docs/threat-model.md for the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 88,026 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3
- lambda_sql_runner/requirements.txt (capture: captured) — dependency clues: PyMySQL

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-04T03:49:26Z
- Last pushed: 2026-12-04T03:49:02Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ransomware-recovery-drills-for-amazon-rds-and-aurora)
- [README](https://github.com/aws-samples/sample-ransomware-recovery-drills-for-amazon-rds-and-aurora/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ransomware-recovery-drills-for-amazon-rds-and-aurora/issues)
- [Releases](https://github.com/aws-samples/sample-ransomware-recovery-drills-for-amazon-rds-and-aurora/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
