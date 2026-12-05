# apple/python-apple-fm-sdk

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/python-apple-fm-sdk
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T15:17:10+00:00

## Project purpose

Python bindings for Apple's Foundation Models framework, providing access to the on-device foundation model at the core of Apple Intelligence on macOS.

## Why this project is used

Python bindings for access to the on-device model at the core of Apple Intelligence through the Foundation Models framework

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Swift, Shell, C
- Frameworks/libraries: Unknown / not established
- Dependency names: build, myst-parser, setuptools, sphinx, sphinx-autodoc-typehints, sphinx-book-theme, sphinx-copybutton
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: foundation-models-c/Sources/fm-c-example/main.c, src/apple_fm_sdk/__init__.py, src/apple_fm_sdk/c_helpers.py, src/apple_fm_sdk/core.py

## Setup and usage

- Installation: pip install apple-fm-sdk
- Installation: Alternatively, you can use the development install instructions below.
- Basic usage: import apple_fm_sdk as fm
- Basic usage: # Get the default system foundation model
- Basic usage: model = fm.SystemLanguageModel()
- Basic usage: # Check if the model is available
- Basic usage: is_available, reason = model.is_available()
- Basic usage: session = fm.LanguageModelSession()

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/apple/python-apple-fm-sdk/blob/main/README.md
- README SHA: 2f7c6f65d1d8b944d711de9f3eaa01df50076ecb
- Manifests: pyproject.toml, docs/Makefile, docs/requirements.txt
- Sampled source files: foundation-models-c/Sources/fm-c-example/main.c, src/apple_fm_sdk/__init__.py, src/apple_fm_sdk/c_helpers.py, src/apple_fm_sdk/core.py
- Git tree state: captured
- Evidence fingerprint: c80018365243d3ecfffc3b0ac6da4288176b410ab66250733df3968f062cfefd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
