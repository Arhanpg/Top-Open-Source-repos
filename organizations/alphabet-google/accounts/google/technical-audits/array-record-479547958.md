# google/array_record

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/array_record
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T09:26:45+00:00

## Project purpose

ArrayRecord is a new file format derived from Riegeli, achieving a new frontier of IO efficiency. We designed ArrayRecord to support parallel read, write, and random access by record index. ArrayRecord builds on top of Riegeli and supports the same compression algorithms.

## Why this project is used

ArrayRecord is a new file format derived from Riegeli, achieving a new frontier of IO efficiency. We designed ArrayRecord to support parallel read, write, and random access by record index. ArrayRecord builds on top of Riegeli and supports the same compression algorithms.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Python, Starlark, Shell, Linker Script, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: array-record, furo, myst-parser, sphinx, sphinx-autodoc-typehints, sphinx-rtd-theme, sphinxcontrib-napoleon
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: __init__.py, beam/__init__.py, beam/arrayrecordio.py, beam/demo.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/array_record/blob/main/README.md
- README SHA: 0ebad1552ce8f2cea61fcd0787c68fe00df10e07
- Manifests: setup.py, docs/Makefile, docs/requirements.txt, oss/Dockerfile, beam/examples/requirements.txt
- Sampled source files: beam/__init__.py, beam/arrayrecordio.py, beam/demo.py
- Git tree state: captured
- Evidence fingerprint: 6cf6c5b265eed38707a3eb12ff79b0a10d2e910d345c3dacc1ffef50f2c1097e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
