# aws-samples/sample-rds-mysql-upgrade-assistant

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-rds-mysql-upgrade-assistant](https://github.com/aws-samples/sample-rds-mysql-upgrade-assistant)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-rds-mysql-upgrade-assistant/blob/main/README.md)
- README blob SHA: 9c1619ed69f11018b460adc023029331a601f442
- README bytes captured: 25043
- README truncated at capture limit: False
- Repository ID: 1237741759
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:02:23+00:00

### Short excerpt (up to 300 words)

> Download from kiro.dev/downloads: **macOS** ┌─────────────────────────────────────────────────────────────┐ │ Database Administrator **AWS CLI v2** —

### README headings

- RDS MySQL Upgrade Assistant
- Supported Upgrade Paths
- Architecture
- Upgrade Workflow (per instance)
- Prerequisites
- Install mysql client
- macOS
- Add to PATH: export PATH="/opt/homebrew/opt/mysql-client/bin:$PATH"
- Amazon Linux 2023
- Amazon Linux 2
- Ubuntu / Debian
- RHEL / CentOS
- Install jq
- macOS
- Amazon Linux / RHEL
- Ubuntu / Debian
- Quick Start
- 0. Clone the repository
- 1. Discover MySQL 8.0 instances
- 2. Run precheck on an instance
- Using Secrets Manager (recommended)
- Using IAM database authentication
- Using mysql_config_editor (local encrypted credential store)
- Interactive password prompt (fallback)
- Note: Avoid using MYSQL_PWD — it is deprecated in MySQL 8.0 and considered insecure.
- 3. Migrate parameter group and option group
- Parameter group (only if custom)
- Option group (only if custom — e.g., with MARIADB_AUDIT_PLUGIN)
- 4. Create Blue/Green deployment
- 5. Batch upgrade (100+ instances)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install Kiro IDE

> Download from kiro.dev/downloads: **macOS**

### Architecture and design: Architecture

> ┌─────────────────────────────────────────────────────────────┐ │ Database Administrator

### Technology and requirements: Prerequisites

> **AWS CLI v2** —

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 167,446 |
| Python | 18,618 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: hypothesis, mcp, pytest, pytest-asyncio, pytest-cov

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-11-12T09:01:43Z
- Last pushed: 2026-12-06T08:01:07Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-rds-mysql-upgrade-assistant)
- [README](https://github.com/aws-samples/sample-rds-mysql-upgrade-assistant/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-rds-mysql-upgrade-assistant/issues)
- [Releases](https://github.com/aws-samples/sample-rds-mysql-upgrade-assistant/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
