# GoogleCloudPlatform/datastream-bigquery-migration-toolkit

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/datastream-bigquery-migration-toolkit
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T10:03:18+00:00

## Project purpose

Datastream BigQuery Migration Toolkit is an open-source software offered by Google Cloud which makes it easy for customers to migrate from Dataflow's Datastream to BigQuery template to Datastream's native BigQuery replication solution. The toolkit creates a Datastream-compatible BigQuery table in the user's Google Cloud project, and copies the content of a BigQuery table created by Dataflow to the newly created BigQuery table.

## Why this project is used

Datastream BigQuery Migration Toolkit is an open-source software offered by Google Cloud which makes it easy for customers to migrate from Dataflow's Datastream to BigQuery template to Datastream's native BigQuery replication solution. The toolkit creates a Datastream-compatible BigQuery table in the user's Google Cloud project, and copies the content of a BigQuery table created by Dataflow to the newly created BigQuery table.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cachetools, certifi, charset-normalizer, google-api-core, google-auth, google-cloud-bigquery, google-cloud-core, google-cloud-datastream, google-crc32c, google-resumable-media, googleapis-common-protos, grpc-google-iam-v1, grpcio, grpcio-status, idna, packaging, proto-plus, protobuf, pyasn1, pyasn1-modules, python-dateutil, requests, rsa, six, urllib3
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: migration_toolkit/__init__.py, migration_toolkit/common/__init__.py, migration_toolkit/common/argparse_arguments.py, migration_toolkit/common/bigquery_type.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: * The toolkit expects column names in the existing and new BigQuery tables to match exactly (ignoring metadata columns). This should already be the case if no user-defined functions (UDFs) were applied on the table in the Dataflow template.
- Limitations: * Cross-region and cross-project migrations aren't supported.
- Limitations: * The migration works on a per-table basis.
- Limitations: * Supports only Oracle and MySQL sources.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/datastream-bigquery-migration-toolkit/blob/main/README.md
- README SHA: f853cd29265b02ad243e056851a77311af1bf2de
- Manifests: Dockerfile, migration_toolkit/requirements.txt
- Sampled source files: migration_toolkit/__init__.py, migration_toolkit/common/__init__.py, migration_toolkit/common/argparse_arguments.py, migration_toolkit/common/bigquery_type.py
- Git tree state: captured
- Evidence fingerprint: 71a5105fbb524a43400cae119967b51b1fa318a1a2cf2c24110e9290c7b18e28

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
