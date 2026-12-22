# GoogleCloudPlatform/ccaas-observability

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/ccaas-observability
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T09:15:01+00:00

## Project purpose

This repository provides an observability toolkit for **Gemini for CX** (formerly Gemini Enterprise for Customer Experience, or GECX), including Cloud Monitoring dashboards and logs-based metrics for Google CCaaS (calls, chats, errors, platform updates, and metadata milestones) and Dialogflow (Flow, Playbooks & Sentiment), an automated CCaaS Metadata Logging service, interaction tracing utilities, and agent skills for environment discovery and log analysis.

## Why this project is used

This repository provides an observability toolkit for **Gemini for CX** (formerly Gemini Enterprise for Customer Experience, or GECX), including Cloud Monitoring dashboards and logs-based metrics for Google CCaaS (calls, chats, errors, platform updates, and metadata milestones) and Dialogflow (Flow, Playbooks & Sentiment), an automated CCaaS Metadata Logging service, interaction tracing utilities, and agent skills for environment discovery and log analysis.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, HCL, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, google-auth, google-cloud-logging, google-cloud-storage, gunicorn, opentelemetry-proto, protobuf, requests
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ces_tracing/src/main.py, metadata_logging/src/main.py, ces_tracing/src/transform.py, metadata_logging/src/transform.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/ccaas-observability/blob/main/README.md
- README SHA: d0c8f79b095ea728a73b4af2fc7e1a5aca99213e
- Manifests: ces_tracing/src/Dockerfile, ces_tracing/src/requirements.txt, metadata_logging/src/Dockerfile, metadata_logging/src/requirements.txt
- Sampled source files: ces_tracing/src/main.py, metadata_logging/src/main.py, ces_tracing/src/transform.py, metadata_logging/src/transform.py
- Git tree state: captured
- Evidence fingerprint: a2fa041af67c9f965f15fee929fde4dee469ff5f92a1d207e4ad43fec9b67f8c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
