# GoogleCloudPlatform/dlp-pdf-redaction

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/dlp-pdf-redaction
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:15:21+00:00

## Project purpose

This solution provides an automated, serverless way to redact sensitive data from PDF files using Google Cloud Services like Data Loss Prevention (DLP), Cloud Workflows, and Cloud Run.

## Why this project is used

This solution provides an automated, serverless way to redact sensitive data from PDF files using Google Cloud Services like Data Loss Prevention (DLP), Cloud Workflows, and Cloud Run.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, PyPDF2, google-cloud-bigquery, google-cloud-dlp, google-cloud-storage, gunicorn, pytesseract
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/dlp-runner/main.py, src/findings-writer/main.py, src/pdf-merger/main.py, src/pdf-splitter/main.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/dlp-pdf-redaction/blob/main/README.md
- README SHA: 5f9529a99d606e97dc114b5c03e270e4a6428fa2
- Manifests: src/dlp-runner/Dockerfile, src/dlp-runner/requirements.txt, src/findings-writer/Dockerfile, src/findings-writer/requirements.txt, src/pdf-merger/Dockerfile, src/pdf-merger/requirements.txt
- Sampled source files: src/dlp-runner/main.py, src/findings-writer/main.py, src/pdf-merger/main.py, src/pdf-splitter/main.py
- Git tree state: captured
- Evidence fingerprint: f7887bfed4c76af1b94cd35ecd926afe09d5eafe5d9a83362239c136d9ea66a6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
