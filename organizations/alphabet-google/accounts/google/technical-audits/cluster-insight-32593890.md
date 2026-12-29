# google/cluster-insight

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/cluster-insight
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T21:31:34+00:00

## Project purpose

Cluster Insight is a Kubernetes service that collects runtime metadata about resources in a Kubernetes cluster, and infers relationships between them to create a *context graph*.

## Why this project is used

Cluster Insight is a Kubernetes service that collects runtime metadata about resources in a Kubernetes cluster, and infers relationships between them to create a *context graph*.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, HTML, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: flask, flask-cors, requests
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: collector/collector.py, collector/collector_error.py, collector/collector_test.py, collector/constants.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/cluster-insight/blob/master/README.md
- README SHA: 971a0075a87eae4b9e0ec938fee27fd0d96a7dfa
- Manifests: collector/Dockerfile, collector/Makefile, collector/requirements.txt
- Sampled source files: collector/collector.py, collector/collector_error.py, collector/collector_test.py, collector/constants.py
- Git tree state: captured
- Evidence fingerprint: 36430cc20f53100e17136e6a5628321f71ec42f2e396c73de382de272dcd379c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
