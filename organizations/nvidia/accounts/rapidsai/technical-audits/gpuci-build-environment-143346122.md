# rapidsai/gpuci-build-environment

- Company: NVIDIA
- Account: rapidsai
- Repository: https://github.com/rapidsai/gpuci-build-environment
- Default branch: branch-23.08
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:24:31+00:00

## Project purpose

This repo contains Docker images used by gpuCI and release images for RAPIDS. Additional gpuCI users also have custom images in this repo.

## Why this project is used

Common build environment used by gpuCI for building RAPIDS

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ci/gpuci/run.sh, templates/ci/checks/changelog.sh, templates/ci/checks/style.sh, templates/ci/cpu/cpubuild.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/rapidsai/gpuci-build-environment/blob/branch-23.08/README.md
- README SHA: 6fc37bd64c11e461949c4119b1e5a244b2f6d803
- Manifests: miniforge-cuda-l4t/Dockerfile, miniforge-cuda/Dockerfile, rapidsai-driver/Dockerfile, rapidsai-l4t/Dockerfile
- Sampled source files: ci/gpuci/run.sh, templates/ci/checks/changelog.sh, templates/ci/checks/style.sh, templates/ci/cpu/cpubuild.sh
- Git tree state: captured
- Evidence fingerprint: dcc7aa646729eb0c7a12adceae854af32f99d770bc10e97c67f70e192b7f155c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
