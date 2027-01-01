# NVIDIA/nv-one-logger

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/nv-one-logger
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:08:40+00:00

## Project purpose

This repo is designed as a mono-repo for various nv-one-logger projects. Each project is independent (has its own CI/CD rules, is published as a separate docker image, etc).

## Why this project is used

nv-one-logger enables tracking of GPU application progress over time and can help to identify overhead from workload and cluster inefficiencies to provide efficiency metrics.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: StrEnum, lightning, nv-one-logger-core, nv-one-logger-training-telemetry, opentelemetry-api, opentelemetry-sdk, overrides, pydantic, setuptools, toml, typing-extensions
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: nv_one_logger/one_logger_core/src/nv_one_logger/api/__init__.py, nv_one_logger/one_logger_core/src/nv_one_logger/api/config.py, nv_one_logger/one_logger_core/src/nv_one_logger/api/one_logger_provider.py, nv_one_logger/one_logger_core/src/nv_one_logger/api/recorder.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/nv-one-logger/blob/main/README.md
- README SHA: eccb1cda570286e40fe2fbf5a6db640cc2c54cc1
- Manifests: nv_one_logger/one_logger_core/Makefile, nv_one_logger/one_logger_core/pyproject.toml, nv_one_logger/one_logger_otel/Makefile, nv_one_logger/one_logger_otel/pyproject.toml, nv_one_logger/one_logger_pytorch_lightning_integration/Makefile, nv_one_logger/one_logger_pytorch_lightning_integration/pyproject.toml
- Sampled source files: nv_one_logger/one_logger_core/src/nv_one_logger/api/__init__.py, nv_one_logger/one_logger_core/src/nv_one_logger/api/config.py, nv_one_logger/one_logger_core/src/nv_one_logger/api/one_logger_provider.py, nv_one_logger/one_logger_core/src/nv_one_logger/api/recorder.py
- Git tree state: captured
- Evidence fingerprint: fe59d9d58d3aee4126ca203d6810872fac707428c68fb22ad90f0ef1d1433656

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
