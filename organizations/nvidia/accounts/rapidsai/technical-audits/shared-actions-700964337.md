# rapidsai/shared-actions

- Company: NVIDIA
- Account: rapidsai
- Repository: https://github.com/rapidsai/shared-actions
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-10T13:20:51+00:00

## Project purpose

Contains all of the shared composite actions used by RAPIDS. Several of these actions use a pattern that we refer to as "dispatch actions." The general idea of a dispatch action is to make it easier to depend on other actions at a specific revision, and also to simplify using files beyond a given action .yml file.

## Why this project is used

Contains all of the shared composite actions used by RAPIDS. Several of these actions use a pattern that we refer to as "dispatch actions." The general idea of a dispatch action is to make it easier to depend on other actions at a specific revision, and also to simplify using files beyond a given action .yml file.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, Python, XSLT, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: check_nightly_success/check-nightly-success/check.py, ci/run_release_catalog_tests.sh, ci/test_release_catalog_schemas.py, release-catalog/error.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/rapidsai/shared-actions/blob/main/README.md
- README SHA: 3ab3f2d5f756be7b82e65c9018bb4780fe24c35f
- Manifests: pyproject.toml, trigger-workflow-and-wait/Dockerfile
- Sampled source files: check_nightly_success/check-nightly-success/check.py, ci/run_release_catalog_tests.sh, ci/test_release_catalog_schemas.py, release-catalog/error.sh
- Git tree state: captured
- Evidence fingerprint: 57f938f6e5feedebbcff94bb350d6c3fa1c4c8927c9d8fb5c3d6e6482556afbe

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
