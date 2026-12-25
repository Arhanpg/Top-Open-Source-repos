# aws/aws-xray-sdk-python

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-xray-sdk-python
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:16:04+00:00

## Project purpose

[The AWS X-Ray SDKs will enter maintenance mode on **February 25, 2026**][xray-sdk-daemon-timeline]. During maintenance mode, the X-Ray SDKs and Daemon will only receive critical bug fixes and security updates, and will not be updated to support new features.

## Why this project is used

AWS X-Ray SDK for the Python programming language

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, HCL, HTML, Dockerfile, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, SQLAlchemy, Werkzeug, aws_xray_sdk, boto3, certifi, chardet, flask-sqlalchemy, idna, requests, urllib3
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aws_xray_sdk/core/__init__.py, aws_xray_sdk/core/async_context.py, aws_xray_sdk/core/async_recorder.py, aws_xray_sdk/core/context.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-xray-sdk-python/blob/master/README.md
- README SHA: d268e80880e1cda14481218315536acc7caf132a
- Manifests: setup.py, docs/Makefile, sample-apps/flask/Dockerfile, sample-apps/flask/requirements.txt
- Sampled source files: aws_xray_sdk/core/__init__.py, aws_xray_sdk/core/async_context.py, aws_xray_sdk/core/async_recorder.py, aws_xray_sdk/core/context.py
- Git tree state: captured
- Evidence fingerprint: febc58d138e96baf9ef4edc154299100f80b61f32802c754191266c3d3a90f3c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
