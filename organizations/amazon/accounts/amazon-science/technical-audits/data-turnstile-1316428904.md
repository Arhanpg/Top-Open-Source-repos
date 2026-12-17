# amazon-science/data-turnstile

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/data-turnstile
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:11:10+00:00

## Project purpose

A scalable open framework for generating synthetic function-calling training data. Given API definitions, Turnstile generates multi-turn interactions where an AI assistant reasons about user requests, selects appropriate APIs, and handles real-world complexities — authentication, errors, parallel calls, and multi-step workflows.

## Why this project is used

A scalable open framework for generating synthetic function-calling training data. Given API definitions, Turnstile generates multi-turn interactions where an AI assistant reasons about user requests, selects appropriate APIs, and handles real-world complexities — authentication, errors, parallel calls, and multi-step workflows.

## Core features

- **Config-driven:** YAML controls everything — APIs, templates, personas, sampling params.: **Config-driven:** YAML controls everything — APIs, templates, personas, sampling params.
  - Evidence: README.md#Features
- **Extensible:** Add new domains by providing API definitions + interaction templates.: **Extensible:** Add new domains by providing API definitions + interaction templates.
  - Evidence: README.md#Features
- **Quality-aware:** Per-role validation catches hallucinations, schema violations, and structural errors during generation. Failed roles are retried with error c: **Quality-aware:** Per-role validation catches hallucinations, schema violations, and structural errors during generation. Failed roles are retried with error context.
  - Evidence: README.md#Features
- **Scalable:** Multi-server vLLM support for parallel generation across GPUs.: **Scalable:** Multi-server vLLM support for parallel generation across GPUs.
  - Evidence: README.md#Features

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: pyyaml, requests
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: turnstile/core/__init__.py, turnstile/core/api_library.py, turnstile/core/data_generation.py, turnstile/core/errors.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/data-turnstile/blob/main/README.md
- README SHA: ca115a8aa637648af6b7a25201599507bcef3cba
- Manifests: requirements.txt
- Sampled source files: turnstile/core/__init__.py, turnstile/core/api_library.py, turnstile/core/data_generation.py, turnstile/core/errors.py
- Git tree state: captured
- Evidence fingerprint: c53aa3a6b9472152784879094e51b2d66c4823ddbf3242dfdd8de479d449d909

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
