# awslabs/amazon-documentdb-tools

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-documentdb-tools
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T07:54:08+00:00

## Project purpose

This repository contains several tools to help users with Amazon DocumentDB including migration, monitoring, and performance. A few of the most popular tools are listed below but there are additional tools in the migration, monitoring, operations, and performance folders.

## Why this project is used

Tools for use with the Amazon DocumentDB managed document database service.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, CSS, Shell, HTML, JavaScript, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, botocore, deepdiff, humanize, pymongo, rich
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: migration/cosmos-db-migration-utility/src/configure/main.py, migration/cosmos-db-migration-utility/src/migrator-app/main.py, performance/prism/app.py, developer/amazon-documentdb-python-client/src/docdb/__init__.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Amazon DocumentDB Compatibility Tool: The DocumentDB Compatibility Tool examines log files from MongoDB or source code from MongoDB applications to determine if there are any queries which use operators that are not supported in Amazon DocumentDB.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-documentdb-tools/blob/master/README.md
- README SHA: 5c1686a7e032edd56cf76474ba6d42c456111966
- Manifests: global-clusters-automation/requirements.txt, index-tool/Dockerfile, index-tool/requirements.txt, developer/amazon-documentdb-python-client/pyproject.toml, migration/data-differ/requirements.txt, migration/dms_buddy/requirements.txt
- Sampled source files: migration/cosmos-db-migration-utility/src/configure/main.py, migration/cosmos-db-migration-utility/src/migrator-app/main.py, performance/prism/app.py, developer/amazon-documentdb-python-client/src/docdb/__init__.py
- Git tree state: captured
- Evidence fingerprint: 60f604a8f1ff1370a72527e8ac37f1bb522bb167594ef985e4506b3a1ed52f70

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
