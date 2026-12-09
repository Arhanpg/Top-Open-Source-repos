# rapidsai/rapids-dask-dependency

- Company: NVIDIA
- Account: rapidsai
- Repository: https://github.com/rapidsai/rapids-dask-dependency
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T00:55:24+00:00

## Project purpose

This repository provides metapackages for pip and conda that centralize the Dask version dependency across RAPIDS. Dask's API instability means that each RAPIDS release must pin to a very specific Dask release to avoid incompatibilities. These metapackages provide a centralized, versioned storehouse for that pinning. The rapids-dask-dependency package encodes both dask and distributed requirements.

## Why this project is used

This repository provides metapackages for pip and conda that centralize the Dask version dependency across RAPIDS. Dask's API instability means that each RAPIDS release must pin to a very specific Dask release to avoid incompatibilities. These metapackages provide a centralized, versioned storehouse for that pinning. The rapids-dask-dependency package encodes both dask and distributed requirements.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: bokeh, dask, distributed
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ci/build_python.sh, ci/build_wheel.sh, ci/check_dask_versions.py, ci/release/update-version.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/rapidsai/rapids-dask-dependency/blob/main/README.md
- README SHA: 759ae74905d37278f82a42d72fb920c86229903c
- Manifests: pyproject.toml, setup.py
- Sampled source files: ci/build_python.sh, ci/build_wheel.sh, ci/check_dask_versions.py, ci/release/update-version.sh
- Git tree state: captured
- Evidence fingerprint: da03ed9dd8653f84828bfadd86d5aa71322bbe65628f2bdda0d78fa45b23fd9a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
