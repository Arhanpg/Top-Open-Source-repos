# awslabs/dsql-fallback-replicator

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/dsql-fallback-replicator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:22:27+00:00

## Project purpose

dsql-fallback-replicator (dfr): continuous one-way replication from **Aurora DSQL** to **Aurora MySQL** or **Aurora PostgreSQL** (or RDS for MySQL / PostgreSQL), driven by DSQL's change data capture (CDC) stream.

## Why this project is used

dsql-fallback-replicator (dfr): continuous one-way replication from **Aurora DSQL** to **Aurora MySQL** or **Aurora PostgreSQL** (or RDS for MySQL / PostgreSQL), driven by DSQL's change data capture (CDC) stream.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: aurora-dsql-python-connector, boto3, google-crc32c, mysql-connector-python, psycopg, pydantic, pyyaml
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/dsql_fallback_replicator/target/server.py, src/dsql_fallback_replicator/__init__.py, src/dsql_fallback_replicator/activity.py, src/dsql_fallback_replicator/apply/__init__.py

## Setup and usage

- Getting started: On the host, clone the repository:
- Getting started: sudo dnf install -y git
- Getting started: git clone https://github.com/awslabs/dsql-fallback-replicator.git ~/dfr
- Getting started: Then install (for an Aurora MySQL target, add --with-mysql-client for the MariaDB client):
- Getting started: sudo sh ~/dfr/deploy/install.sh
- Getting started: It ends with the next step, dfr configure. From there, follow
- Getting started: **docs/getting-started.md**
- Getting started: (한국어): the configuration from a few questions, the AWS

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/dsql-fallback-replicator/blob/main/README.md
- README SHA: 3ec272a0429c92c49e94c7ca4298b84865ff809d
- Manifests: pyproject.toml
- Sampled source files: src/dsql_fallback_replicator/target/server.py, src/dsql_fallback_replicator/__init__.py, src/dsql_fallback_replicator/activity.py, src/dsql_fallback_replicator/apply/__init__.py
- Git tree state: captured
- Evidence fingerprint: 99753f5cda9d523407794d91db7cc0d2f5df401bd0b3faec3360999edee8ed45

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
