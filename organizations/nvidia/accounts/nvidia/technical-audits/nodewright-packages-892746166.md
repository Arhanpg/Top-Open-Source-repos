# NVIDIA/nodewright-packages

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/nodewright-packages
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:15:09+00:00

## Project purpose

*Formerly known as Skyhook Packages*

## Why this project is used

Packages for the Skyhook Kubernetes Operator.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, Python, Dockerfile, Makefile, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: bind-mount/skyhook_dir/bind_mount.sh, bind-mount/skyhook_dir/install.sh, bind-mount/skyhook_dir/install_check.sh, bind-mount/skyhook_dir/post_interrupt.sh

## Setup and usage

- Getting Started: 1. **Choose a package** that fits your use case:
- Getting Started: - shellscript for custom scripts and automation
- Getting Started: - bind-mount for a persistent alias to an existing host filesystem
- Getting Started: - tuning for system-level configuration management
- Getting Started: - tuned for automated performance tuning with the tuned daemon
- Getting Started: - kdump for kernel crash dump collection and debugging
- Getting Started: 2. **Review the package README** for specific usage instructions and examples
- Getting Started: 3. **Create a NodeWright Custom Resource** referencing the package

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/nodewright-packages/blob/main/README.md
- README SHA: dad3951eed6139da2c3e204f24ff9dc9ad472445
- Manifests: makefile, bind-mount/Dockerfile, copy-fail/Dockerfile, kata-containers/Dockerfile, kdump/Dockerfile, nvidia-setup/Dockerfile
- Sampled source files: bind-mount/skyhook_dir/bind_mount.sh, bind-mount/skyhook_dir/install.sh, bind-mount/skyhook_dir/install_check.sh, bind-mount/skyhook_dir/post_interrupt.sh
- Git tree state: captured
- Evidence fingerprint: 60485255c518b7be9fc2932c9547802ca22af085a3ad09baa6121fd84e7ff37e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
