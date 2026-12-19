# GoogleCloudPlatform/bigquery-record-manager

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/bigquery-record-manager
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T00:00:12+00:00

## Project purpose

This repository contains the Record Manager service for BigQuery, an open-source extension to BQ that automates the purging and archiving of BQ tables to Google Cloud Storage. The service takes as input a set of BQ tables that are tagged with a data retention policy. It reads the tags from Data Catalog and executes the policies specified in the tags.

## Why this project is used

This repository contains the Record Manager service for BigQuery, an open-source extension to BQ that automates the purging and archiving of BQ tables to Google Cloud Storage. The service takes as input a set of BQ tables that are tagged with a data retention policy. It reads the tags from Data Catalog and executes the policies specified in the tags.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: google-cloud-bigquery, google-cloud-datacatalog, google-cloud-logging, google-cloud-storage, pytz
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Service.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/bigquery-record-manager/blob/main/README.md
- README SHA: 141d4ffcdc3f284e62cf2b75a3555a31ac955b46
- Manifests: Dockerfile, requirements.txt
- Sampled source files: Service.py
- Git tree state: captured
- Evidence fingerprint: 60d690331b5810ea9b13dc807e779e80b7798fc1a23be31bc03ac697c6bb3e53

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
