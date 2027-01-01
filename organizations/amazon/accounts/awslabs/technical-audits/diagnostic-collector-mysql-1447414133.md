# awslabs/diagnostic-collector-mysql

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/diagnostic-collector-mysql
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:06:55+00:00

## Project purpose

A Python-based database health check and reporting tool for MySQL, Aurora MySQL, and MariaDB databases.

## Why this project is used

A Python-based database health check and reporting tool for MySQL, Aurora MySQL, and MariaDB databases.

## Core features

- **Multi-Engine Support**: MySQL 8.0+, Aurora MySQL 8.0+, MariaDB 11.4+: **Multi-Engine Support**: MySQL 8.0+, Aurora MySQL 8.0+, MariaDB 11.4+
  - Evidence: README.md#Features
- **Comprehensive Diagnostics**: Server info, replication, performance, memory, storage, tables, indexes, security, connections, locks, I/O, and more: **Comprehensive Diagnostics**: Server info, replication, performance, memory, storage, tables, indexes, security, connections, locks, I/O, and more
  - Evidence: README.md#Features
- **Multiple Output Formats**: HTML, JSON, Markdown, Plain Text: **Multiple Output Formats**: HTML, JSON, Markdown, Plain Text
  - Evidence: README.md#Features
- **Health Overview Dashboard**: At-a-glance health status with critical issues, warnings, and OK indicators: **Health Overview Dashboard**: At-a-glance health status with critical issues, warnings, and OK indicators
  - Evidence: README.md#Features
- **Section Filtering**: Run specific diagnostic sections or all sections: **Section Filtering**: Run specific diagnostic sections or all sections
  - Evidence: README.md#Features
- **Back-Off Protection**: Automatically backs off when database is under heavy load: **Back-Off Protection**: Automatically backs off when database is under heavy load
  - Evidence: README.md#Features
- **Graceful Interruption**:: **Graceful Interruption**:
  - Evidence: README.md#Features
- The first Ctrl-C asks the server to cancel the running statement with KILL QUERY, the way the mysql client does.: The first Ctrl-C asks the server to cancel the running statement with KILL QUERY, the way the mysql client does.
  - Evidence: README.md#Features
- The collection then stops, and a partial report is written if any results were collected.: The collection then stops, and a partial report is written if any results were collected.
  - Evidence: README.md#Features
- A second Ctrl-C exits immediately, without waiting for the running statement.: A second Ctrl-C exits immediately, without waiting for the running statement.
  - Evidence: README.md#Features
- **Dry-Run Mode**: Validate configuration without connecting to database: **Dry-Run Mode**: Validate configuration without connecting to database
  - Evidence: README.md#Features

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: mysql-connector-python
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: diagnostic_collector_mysql/__main__.py, diagnostic_collector_mysql/cli.py, diagnostic_collector_mysql/core/__init__.py, diagnostic_collector_mysql/core/connection_manager.py

## Setup and usage

- 5. Memory Configuration & Usage (15 subsections): Comprehensive memory analysis and troubleshooting.
- 5. Memory Configuration & Usage (15 subsections): | Subsection | Description |
- 5. Memory Configuration & Usage (15 subsections): |------------|-------------|
- 5. Memory Configuration & Usage (15 subsections): | Global Memory Buffers | InnoDB buffer pool, key buffer, query cache sizes |
- 5. Memory Configuration & Usage (15 subsections): | Per-Connection Memory Buffers | sort_buffer, join_buffer, read_buffer with max connections estimate |
- 5. Memory Configuration & Usage (15 subsections): | Global Memory Usage - Top Components | Actual memory by MySQL component from Performance Schema |
- 5. Memory Configuration & Usage (15 subsections): | Memory Usage by Thread | Memory consumption per connection/background thread |
- 5. Memory Configuration & Usage (15 subsections): | Memory Usage by User Account | Memory grouped by database user |

## Limitations and caveats

- 9. Security Configuration (14 subsections): Security audit and vulnerability identification.
- 9. Security Configuration (14 subsections): | Subsection | Description |
- 9. Security Configuration (14 subsections): |------------|-------------|
- 9. Security Configuration (14 subsections): | Locked Accounts | Accounts that are locked |
- 9. Security Configuration (14 subsections): | Accounts with Expired Passwords | Accounts requiring password reset |
- 9. Security Configuration (14 subsections): | Accounts with Empty Passwords | Critical: accounts without passwords |
- 9. Security Configuration (14 subsections): | Accounts with Wildcard Hosts | Accounts allowing connections from any IP |
- 9. Security Configuration (14 subsections): | Users with Elevated Privileges | Users with SUPER, ALL, or admin privileges |

## Evidence and provenance

- README: https://github.com/awslabs/diagnostic-collector-mysql/blob/main/README.md
- README SHA: cb933a8c520bdc8cd45eafd688ddfc239f56f3a9
- Manifests: pyproject.toml
- Sampled source files: diagnostic_collector_mysql/__main__.py, diagnostic_collector_mysql/cli.py, diagnostic_collector_mysql/core/__init__.py, diagnostic_collector_mysql/core/connection_manager.py
- Git tree state: captured
- Evidence fingerprint: e180c39069ebf48907e62b9745020ede00a29392e96285060ad78455eeb79f1d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
