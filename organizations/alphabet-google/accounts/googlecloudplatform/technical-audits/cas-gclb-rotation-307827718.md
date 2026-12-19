# GoogleCloudPlatform/cas-gclb-rotation

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cas-gclb-rotation
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:36:00+00:00

## Project purpose

This is a sample solution that periodically checks the status of Google Cloud internal or external HTTP(S) load balancers and rotates their certificates (using a configured CA on Certificate Authority Service) when they reach a given percentage of their lifetime.

## Why this project is used

A sample solution that periodically checks the status of SSL proxy load balancers and rotates their certificates from a configured Private CA when they reach a given threshold.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, PyYAML, cryptography, google-api-python-client, ptvsd, requests
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app/app.py, app/cert_rotator.py, app/config.py, app/crypto_utils.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: The following features are currently not supported:
- Limitations: - Multiple certificates for a single load balancer. Currently, this tool only looks at the first certificate and replaces that.
- Limitations: - Publicly-trusted certificates. To automate rotation of publicly-trusted certificates, see Using Google-managed SSL certificates.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cas-gclb-rotation/blob/main/README.md
- README SHA: 6da4ee299ae1529554f4cbb8e3e6ce81d0d60efc
- Manifests: app/Dockerfile, app/requirements.txt
- Sampled source files: app/app.py, app/cert_rotator.py, app/config.py, app/crypto_utils.py
- Git tree state: captured
- Evidence fingerprint: 3384eab7fbb8c3cfcaf40aad27e2ba3b29e94ba12040d99581f999d1839888a0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
