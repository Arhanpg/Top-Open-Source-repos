# aws-samples/amazon-congnito-user-pool-exporter

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-congnito-user-pool-exporter
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:32:36+00:00

## Project purpose

This script that leverages the AWS Boto API to export a cognito user pool to a CSV file. The CSV file can then be used to re-hydrate another Cognito user pool with users.

## Why this project is used

Python script that exports Amazon Cognito user pool to a csv file. This file can be used to restore the user pool at a later point in time.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: argparse, boto, boto3, botocore
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/common/__init__.py, src/common/utilities.py, src/pooltool.py

## Setup and usage

- Usage: For up-to-date inline help documentation type the following:
- Usage: python pooltool.py --help

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-congnito-user-pool-exporter/blob/main/readme.md
- README SHA: 3a9d4fc19a48151c441e158798a760730d990ba2
- Manifests: requirements.txt
- Sampled source files: src/common/utilities.py, src/pooltool.py
- Git tree state: captured
- Evidence fingerprint: bcb7aa4e89e6a246f5c56fb687a099ebff438424802211c4800c92716e5bbe54

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
