# rapidsai/rapids-build-backend

- Company: NVIDIA
- Account: rapidsai
- Repository: https://github.com/rapidsai/rapids-build-backend
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T02:17:13+00:00

## Project purpose

rapids-build-backend is an adapter around PEP517 builders that provides support for key RAPIDS requirements.

## Why this project is used

RAPIDS-specific wrapper around PEP 517 build backends

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, CMake
- Frameworks/libraries: Unknown / not established
- Dependency names: PyYAML, packaging, rapids-dependency-file-generator, tomlkit
- Build/package tools: CMake configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ci/build_python.sh, ci/build_wheel.sh, ci/check_style.sh, ci/validate_wheel.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/rapidsai/rapids-build-backend/blob/main/README.md
- README SHA: 6817432fb957e337872682ffcef3d4f0e25f0275
- Manifests: pyproject.toml, tests/rapids-test-dummy/pyproject.toml, tests/templates/CMakeLists.txt, tests/templates/pyproject.toml, tests/templates/setup.py
- Sampled source files: ci/build_python.sh, ci/build_wheel.sh, ci/check_style.sh, ci/validate_wheel.sh
- Git tree state: captured
- Evidence fingerprint: 20f3e62c41e495bcd274db022c23a1d47d9c1fd288af282e9202ee1b84ee8746

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
