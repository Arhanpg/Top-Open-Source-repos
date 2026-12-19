# google/aura-inspector

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/aura-inspector
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:23:57+00:00

## Project purpose

This is not an officially supported Google product. This project is not eligible for the Google Open Source Software Vulnerability Rewards Program.

## Why this project is used

This is not an officially supported Google product. This project is not eligible for the Google Open Source Software Vulnerability Rewards Program.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: requests
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/aura_cli.py, src/aura_helper.py, src/colored_logger.py

## Setup and usage

- Getting Started: The help menu can be invoked using the -h flag, which provides a list of configurations.
- Getting Started: python3 aura_cli.py -h
- Getting Started: usage: python3 aura_cli.py [-h] [-u URL] [-c COOKIES] [-o OUTPUT_DIR] [-l OBJECT_LIST] [-d] [-v] [-p PROXY] [-k] [-a] [--app APP] [--aura AURA] [--context CONTEXT] [--token TOKEN] [--no-gql] [-r AURA_REQUEST_FILE]
- Getting Started: -h, --help show this help message and exit
- Getting Started: -u, --url URL Root URL of Salesforce application to audit
- Getting Started: -c, --cookies COOKIES
- Getting Started: Cookies after authenticating to Salesforce application
- Getting Started: -o, --output-dir OUTPUT_DIR

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/aura-inspector/blob/main/README.md
- README SHA: 4df12240dc32252569fa7b15223cd6dc4f62df35
- Manifests: pyproject.toml, requirements.txt
- Sampled source files: src/aura_cli.py, src/aura_helper.py, src/colored_logger.py
- Git tree state: captured
- Evidence fingerprint: 2a677deb69fa0a394f814a100abf7e4f73b68cd392a155851d1493a3a142cafb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
