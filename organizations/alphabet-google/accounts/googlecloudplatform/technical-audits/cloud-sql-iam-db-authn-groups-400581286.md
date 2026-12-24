# GoogleCloudPlatform/cloud-sql-iam-db-authn-groups

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-sql-iam-db-authn-groups
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:16:18+00:00

## Project purpose

Cloud SQL for MySQL 8.0+ has support for [Group IAM Authentication][group-iam-auth]. We recommend all MySQL 8.0+ customers use this feature instead of the workaround here.

## Why this project is used

Example of how to enable Cloud SQL IAM Database Authentication for Groups

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: PyMySQL, SQLAlchemy, aiohttp, cloud-sql-python-connector, google-auth, google-cloud-logging, hypercorn, pg8000, quart
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app.py, iam_groups_authn/__init__.py, iam_groups_authn/iam_admin.py, iam_groups_authn/mysql.py

## Setup and usage

- Installation: To run this example app successfully, please clone this repository to an environment that thas the Google Cloud SDK installed and initialized. (Install and initialize the Cloud SDK)
- Installation: git clone https://github.com/GoogleCloudPlatform/cloud-sql-iam-db-authn-groups
- Installation: Step into the code directory.
- Installation: cd cloud-sql-iam-db-authn-groups
- Installation: Make sure the desired Google Cloud project is set. (Creating a project)
- Installation: Replace the following values:
- Installation: - PROJECT_ID: The Google Cloud project ID.
- Installation: gcloud config set project

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-sql-iam-db-authn-groups/blob/main/README.md
- README SHA: eec95ddd2b97c850042b9dedbf8b784caa68be44
- Manifests: Dockerfile, requirements.txt, setup.py
- Sampled source files: app.py, iam_groups_authn/__init__.py, iam_groups_authn/iam_admin.py, iam_groups_authn/mysql.py
- Git tree state: captured
- Evidence fingerprint: 12d6a0b9ce4c5a5b85e7b1c58cdc1a6ac6d5e3872258a401f9da2306109e9ad0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
