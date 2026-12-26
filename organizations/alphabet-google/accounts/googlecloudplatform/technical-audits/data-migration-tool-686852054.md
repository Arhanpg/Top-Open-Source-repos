# GoogleCloudPlatform/data-migration-tool

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/data-migration-tool
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:09:35+00:00

## Project purpose

As customers migrate from on-prem enterprise data warehouses to the Cloud and specifically BigQuery, there is no single end-to-end migration path and/or solution, to make it easy and scalable. There are several tools available for SQL translation, data transfer and data validation, but these need to be configured, run and managed separately. All of this adds additional time, complexity and risk to the data warehouse migration effort.

## Why this project is used

DMT is an end to end automation of data warehouse migration, focused on extraction, SQL translation, data migration, data validation, etc. The main goal is to reduce migration delivery time

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, HCL, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, PyYAML, Werkzeug, cx_Oracle, google-api-python-client, google-auth, google-cloud-logging, google-cloud-pubsub, google-cloud-secret-manager, google-pso-data-validator, gunicorn, hdfs, jsonpath-ng, teradata, teradatasql, thrift-sasl
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/datamigration/scripts/teradata/agent_controller/main.py, src/translation/dvt/main.py, src/translation/event_listener/main.py, src/common_utils/__init__.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/data-migration-tool/blob/main/README.md
- README SHA: 57902801db99b17fe0b54c4458f165e8b1a3929c
- Manifests: src/translation/dvt/Dockerfile, src/translation/dvt/requirements.txt, src/translation/event_listener/Dockerfile, src/translation/event_listener/requirements.txt, src/datamigration/scripts/teradata/agent_controller/requirements.txt
- Sampled source files: src/datamigration/scripts/teradata/agent_controller/main.py, src/translation/dvt/main.py, src/translation/event_listener/main.py
- Git tree state: captured
- Evidence fingerprint: a71c0470b53604e0ab0a311856b476741117c8427ae6e62972c3afbd5489b731

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
