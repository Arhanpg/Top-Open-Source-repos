# siemens/vilocify-sdk-python

- Company: Siemens
- Account: Siemens
- Repository: https://github.com/siemens/vilocify-sdk-python
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T22:23:47+00:00

## Project purpose

The Python SDK for Vilocify, built using Vilocify's APIv2 JSON:API. This project also includes a CLI tool to manage Vilocify Monitoring Lists e.g. to update or create lists from CycloneDX SBOM files.

## Why this project is used

The Python SDK for Vilocify, built using Vilocify's APIv2 JSON:API. This project also includes a CLI tool to manage Vilocify Monitoring Lists.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: click, cyclonedx-python-lib, requests
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: vilocify/cli.py, scripts/lint.sh, scripts/release.sh, vilocify/__init__.py

## Setup and usage

- CLI usage: 2. Install the CLI with pipx install vilocify-sdk
- CLI usage: 3. Run vilocify --help for documentation of the CLI tool
- SDK usage: The SDK is built on Vilocify's API.
- SDK usage: We recommend you also take a quick look at the raw API docs at https://portal.vilocify.com/documentation.
- SDK usage: In particular, study the "API resources" section and filter[...][...] parameters of main resources.
- SDK usage: Those will come in handy for understanding the models of the SDK and arguments that can be used in .where() methods.
- Installation: Get vilocify-sdk from PyPI.
- Installation: If you use Poetry get it with poetry add vilocify-sdk.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/siemens/vilocify-sdk-python/blob/main/README.md
- README SHA: e43cd23c661a79b22f06beae391e8710ab2a6abe
- Manifests: pyproject.toml
- Sampled source files: vilocify/cli.py, scripts/lint.sh, scripts/release.sh, vilocify/__init__.py
- Git tree state: captured
- Evidence fingerprint: adf156f1f4788b76508185d5340e44a4d0bc48af54c87505d73240f09ffb6e9d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
