# GoogleCloudPlatform/datacatalog-tag-engine

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/datacatalog-tag-engine
- Default branch: dataplex
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:23:55+00:00

## Project purpose

This is the Dataplex branch for Tag Engine. Tag Engine v3 is the newest flavor of Tag Engine that is compatible with both Data Catalog and Dataplex. It is based on the Cloud Run branch and therefore supports VPC-SC, user authentication, role based access control.

## Why this project is used

Tag Engine automates the process of creating, updating, deleting, and populating metadata in bulk with the Google Cloud services Data Catalog and Dataplex. Tag Engine is licensed under the Apache 2 license terms. Please make sure to read, understand and agree to the terms of the LICENSE and CONTRIBUTING files before proceeding.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, HTML, HCL, CSS, Smarty, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, Flask-Session, cachelib, google-api-python-client, google-auth, google-auth-oauthlib, google-cloud-bigquery, google-cloud-core, google-cloud-datacatalog, google-cloud-dataplex, google-cloud-firestore, google-cloud-logging, google-cloud-pubsub, google-cloud-resource-manager, google-cloud-storage, google-cloud-tasks, gunicorn, jsonlines, oauth2client, pytz, pyyaml, requests
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: extensions/query_cookbook/summarize_sql/main.py, extensions/query_cookbook/summarize_users/main.py, extensions/usage_tracking/entry_clicks/main.py, extensions/usage_tracking/tag_creates/main.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/datacatalog-tag-engine/blob/dataplex/README.md
- README SHA: 9d65e2bb5ed61338d4addd391f42b6335c678891
- Manifests: Dockerfile, requirements.txt, extensions/query_cookbook/summarize_sql/requirements.txt, extensions/query_cookbook/summarize_users/requirements.txt, extensions/usage_tracking/entry_clicks/requirements.txt, extensions/usage_tracking/tag_creates/requirements.txt
- Sampled source files: extensions/query_cookbook/summarize_sql/main.py, extensions/query_cookbook/summarize_users/main.py, extensions/usage_tracking/entry_clicks/main.py, extensions/usage_tracking/tag_creates/main.py
- Git tree state: captured
- Evidence fingerprint: 0056356400d74e617b34f6078e4e7ecc953e5f6333d64259ac73a5cad25bba85

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
