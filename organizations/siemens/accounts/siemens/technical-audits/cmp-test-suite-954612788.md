# siemens/cmp-test-suite

- Company: Siemens
- Account: Siemens
- Repository: https://github.com/siemens/cmp-test-suite
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T09:10:38+00:00

## Project purpose

SPDX-FileCopyrightText: Copyright 2024 Siemens AG

## Why this project is used

Automated test suite to evaluate server-side implementations of Certificate Management Protocol (CMP); with support for post-quantum hybrid X.509 certificates

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, RobotFramework, Makefile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, bitstring, cryptography, jinja2, pkilint, pyasn1, pyasn1-alt-modules, pycryptodome, pyhsslms, pytest, pytest-xdist, robotframework, robotframework-requests, tinyec
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: client_tests/cmp_client.py, mock_ca/__init__.py, mock_ca/announcement_handler.py, mock_ca/ca_handler.py

## Setup and usage

- Quick start with Docker: On a system where Docker is available, the easiest way to run the test suite is docker run --rm -it ghcr.io/siemens/cmp-test. This will invoke a smoke test just to confirm that the basics are in place. Add --help to learn about what other commands are available.
- Quick start with Docker: To run a minimal test against an actual CA, try docker run --rm -it ghcr.io/siemens/cmp-test --minimal http://example.com --ephemeral (replace the URL with your CMP endpoint).
- Quick start with Docker: A thorough evaluation that covers all the features of CMP requires a configuration file, where you specify preshared passwords, keys, algorithms to use, etc. (see --customconfig for details).
- Advanced usage: While the Docker-based approach makes it easy to get started, it essentially treats the test suite as a black box. However, if you want to customize, extend or debug it, it is necessary to dive deeper and understand how it works "under the hood".
- Usage: 1. Activate the virtual environment.
- Usage: 2. Navigate into the test suite: cd cmp-test-suite.
- Usage: 3. Adjust the settings in the config/local.resource file to match your environment.
- Usage: - To run the smoke test, this step is not necessary.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/siemens/cmp-test-suite/blob/main/readme.md
- README SHA: 1508b0100043384a3655b92853bfb0c53e19255f
- Manifests: Makefile, pyproject.toml
- Sampled source files: client_tests/cmp_client.py, mock_ca/__init__.py, mock_ca/announcement_handler.py, mock_ca/ca_handler.py
- Git tree state: captured
- Evidence fingerprint: fbb81ff6b698c5fc3d24626d6dbfc07c39b7bfab5494a7bf964f8436622f6ac8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
