# NVIDIA/gpu-driver-container

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/gpu-driver-container
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T08:58:12+00:00

## Project purpose

The NVIDIA GPU driver container allows the provisioning of the NVIDIA driver through the use of containers.

## Why this project is used

The NVIDIA GPU driver container allows the provisioning of the NVIDIA driver through the use of containers.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, Dockerfile, Makefile, Go, HCL
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: vgpu/src/vgpu-util.go, .github/scripts/merge-oci-archives.sh, .github/scripts/test-verify-manifest-match.sh, .github/scripts/verify-manifest-match.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/gpu-driver-container/blob/main/README.md
- README SHA: ccd260f0c16d1d5e1bea87ebfb66973f6c27ed84
- Manifests: Makefile, base/Dockerfile, ci/Dockerfile, rhel10/Dockerfile, rhel8/Dockerfile, rhel9/Dockerfile
- Sampled source files: vgpu/src/vgpu-util.go, .github/scripts/merge-oci-archives.sh, .github/scripts/test-verify-manifest-match.sh, .github/scripts/verify-manifest-match.sh
- Git tree state: captured
- Evidence fingerprint: 86327f6dd2bded0683011eacdb6aa81b696685007eee6fd202e94869031e31f9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
