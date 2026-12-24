# GoogleCloudPlatform/cloud-sql-python-connector

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-sql-python-connector
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:28:02+00:00

## Project purpose

[colab-badge]: https://colab.research.google.com/assets/colab-badge.svg [colab-notebook]: https://colab.research.google.com/github/GoogleCloudPlatform/cloud-sql-python-connector/blob/main/samples/notebooks/postgres_python_connector.ipynb [ci-badge]: https://github.com/GoogleCloudPlatform/cloud-sql-python-connector/actions/workflows/tests.yml/badge.svg?event=push [ci-build]: https://github.com/GoogleCloudPlatform/cloud-sql-python-connector/actions/workflows/tests.yml?query=event%3Apush+branch%3Amain [pypi-badge]: https://img.shields.io/pypi/v/cloud-sql-python-connector [pypi-docs]: https://pypi.org/project/cloud-sql-python-connector [pypi-downloads]: https://img.shields.io/pypi/dm/cloud-sql-python-connector.svg [python-versions]: https://img.shields.io/pypi/pyversions/cloud-sql-python-connector

## Why this project is used

A Python library for connecting securely to your Cloud SQL instances.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, PyMySQL, Requests, aiohttp, certifi, cloud-sql-python-connector, cryptography, dnspython, filelock, google-auth, google-cloud-secret-manager, google-cloud-sql, gunicorn, idna, packaging, pip, sqlalchemy, urllib3, virtualenv
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: samples/cloudrun/mysql/main.py, samples/cloudrun/postgres/main.py, samples/cloudrun/sqlserver/main.py, build.sh

## Setup and usage

- Installation: You can install this library with pip install, specifying the driver
- Installation: based on your database dialect.
- Usage: This package provides several functions for authorizing and encrypting
- Usage: connections. These functions are used with your database driver to connect to
- Usage: your Cloud SQL instance.
- Usage: The instance connection name for your Cloud SQL instance is always in the
- Usage: format "project:region:instance".
- Async Driver Usage: The Cloud SQL Connector is compatible with

## Limitations and caveats

- Backwards compatibility: Hybrid post-quantum key exchange is backwards-compatible. On OpenSSL 3.5+,
- Backwards compatibility: Python's ssl module advertises both hybrid (X25519MLKEM768) and classical
- Backwards compatibility: (X25519, secp256r1, etc.) groups in the TLS 1.3 ClientHello. If either the
- Backwards compatibility: client runtime (OpenSSL < 3.5) or the Cloud SQL instance only supports
- Backwards compatibility: classical groups, the TLS 1.3 handshake automatically falls back to classical

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-sql-python-connector/blob/main/README.md
- README SHA: dd4d5aed593b2d466371601d2478669dc638e133
- Manifests: pyproject.toml, requirements.txt, samples/cloudrun/mysql/Dockerfile, samples/cloudrun/mysql/requirements.txt, samples/cloudrun/postgres/Dockerfile, samples/cloudrun/postgres/requirements.txt
- Sampled source files: samples/cloudrun/mysql/main.py, samples/cloudrun/postgres/main.py, samples/cloudrun/sqlserver/main.py, build.sh
- Git tree state: captured
- Evidence fingerprint: e60e80d51c7a08681a962ce116911318308eadbea1840e5ef3271fc53d323d41

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
