# GoogleCloudPlatform/ccaas-audio-redaction

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/ccaas-audio-redaction
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T22:31:22+00:00

## Project purpose

Welcome to the Speech Redaction Framework (SRF), a solution for redacting Personally Identifiable Information (PII) from audio files on Google Cloud.

## Why this project is used

Welcome to the Speech Redaction Framework (SRF), a solution for redacting Personally Identifiable Information (PII) from audio files on Google Cloud.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, HCL, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, ffmpeg-python, flask, functions-framework, google-cloud-dataflow-client, google-cloud-dlp, google-cloud-speech, google-cloud-storage, gunicorn, pydub
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: v1/dataflow-worker/cloud-run-gcs-trigger/main.py, v1/dataflow-worker/cloud-run-insights-trigger/main.py, v1/dataflow-worker/main.py, v2/cloud-run-orchestrator/main.py

## Setup and usage

- Getting Started: Please navigate into either the v1 or v2 directory to read their respective architecture guides and deployment instructions.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/ccaas-audio-redaction/blob/main/README.md
- README SHA: 8d7cde2a6d80deea199b26d271a91342b5abecf3
- Manifests: v1/dataflow-worker/Dockerfile, v1/dataflow-worker/requirements.txt, v2/cloud-run-orchestrator/Dockerfile, v2/cloud-run-orchestrator/requirements.txt, v1/dataflow-worker/cloud-run-gcs-trigger/requirements.txt, v1/dataflow-worker/cloud-run-insights-trigger/requirements.txt
- Sampled source files: v1/dataflow-worker/cloud-run-gcs-trigger/main.py, v1/dataflow-worker/cloud-run-insights-trigger/main.py, v1/dataflow-worker/main.py, v2/cloud-run-orchestrator/main.py
- Git tree state: captured
- Evidence fingerprint: 8ce2b305236846b817d87242b58569784c62672635791845e829066386eeb22a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
