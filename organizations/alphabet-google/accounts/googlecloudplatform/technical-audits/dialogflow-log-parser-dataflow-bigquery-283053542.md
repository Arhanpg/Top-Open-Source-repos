# GoogleCloudPlatform/dialogflow-log-parser-dataflow-bigquery

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/dialogflow-log-parser-dataflow-bigquery
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:01:07+00:00

## Project purpose

This repository contains an example of how to leverage Cloud Dataflow and BigQuery to view Dialogflow interactions.

## Why this project is used

This repository contains an example of how to leverage Cloud Dataflow and BigQuery to view Dialogflow interactions.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: stackdriverdataflowbigquery.py

## Setup and usage

- Installation: 1. Enable the Dataflow API
- Installation: gcloud services enable dataflow
- Installation: 2. Create a Storage Bucket for Dataflow Staging
- Installation: gsutil mb gs://[BUCKET_NAME]/
- Installation: 3. Create a folder in the newly created bucket in the Google Cloud Console Storage Browser called __tmp__
- Installation: 4. Create a Pub/Sub Topic
- Installation: gcloud pubsub topics create [TOPIC_NAME]
- Installation: 5. Create a Cloud Logging sink

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/dialogflow-log-parser-dataflow-bigquery/blob/master/README.md
- README SHA: 86416453932707692186be505408cd13105bfd6c
- Manifests: none
- Sampled source files: stackdriverdataflowbigquery.py
- Git tree state: captured
- Evidence fingerprint: 6ca3e3abff11954a585386225a0642c4bd30197c1f95acf3177f0dcad0e85de8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
