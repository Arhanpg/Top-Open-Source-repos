# awslabs/aurora-snapshot-tool

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aurora-snapshot-tool
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T23:50:45+00:00

## Project purpose

The Snapshot Tool for Amazon Aurora automates the task of creating manual snapshots, copying them into a different account and a different region, and deleting them after a specified number of days. It also allows you to specify the backup schedule (at what times and how often) and a retention period in days. This version will only work with Amazon Aurora MySQL and PostgreSQL instances. For a version that works with other Amazon RDS instances, please visit the Snapshot Tool for Amazon RDS.

## Why this project is used

The Snapshot Tool for Amazon Aurora automates the task of creating manual snapshots, copying them into a different account and a different region, and deleting them after a specified number of days

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lambda/copy_snapshots_dest_aurora/lambda_function.py, lambda/copy_snapshots_no_x_account_aurora/lambda_function.py, lambda/delete_old_snapshots_aurora/lambda_function.py, lambda/delete_old_snapshots_dest_aurora/lambda_function.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aurora-snapshot-tool/blob/master/README.md
- README SHA: 15c8a98b6121eb7b33fd133d52ad4aec3ef1ba8f
- Manifests: lambda/Makefile
- Sampled source files: lambda/copy_snapshots_dest_aurora/lambda_function.py, lambda/copy_snapshots_no_x_account_aurora/lambda_function.py, lambda/delete_old_snapshots_aurora/lambda_function.py, lambda/delete_old_snapshots_dest_aurora/lambda_function.py
- Git tree state: captured
- Evidence fingerprint: 9d197045e85c5066fd6a8b0794c849915abf62f1ccaf49a0bd253a0bef3a8bb2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
