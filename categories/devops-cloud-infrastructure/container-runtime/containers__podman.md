---
repository: podman-container-tools/podman
legacy_repository_slug: containers/podman
url: https://github.com/podman-container-tools/podman
category: devops-cloud-infrastructure
subcategory: container-runtime
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: Canonical repository README, go.mod and Apache-2.0 LICENSE inspected
---

# podman-container-tools/podman

**Current canonical repository:** [https://github.com/podman-container-tools/podman](https://github.com/podman-container-tools/podman)  
**Original catalogue candidate:** `containers/podman`  
**Category:** DevOps, cloud and infrastructure / OCI container and pod management  
**Default branch:** `main`  
**Audit status:** Manual static review of the current canonical repository after its owner/repository path moved. No containers, pods, VM or Podman API were run.

## Technology stack

- **Language/runtime:** Go; root `go.mod` declares Go 1.26.8 and module `go.podman.io/podman/v6`.
- **Core library:** libpod for container lifecycle and resource management.
- **Container standards:** OCI and Docker image formats.
- **Supporting components:** Netavark networking, CRIU checkpoint/restore, container image/storage tooling and platform-specific VM backends.
- **CLI/API:** Docker-compatible CLI plus a REST API with Podman-specific extensions.
- **License:** Apache-2.0.

## Core features

- Manages container images, containers, volumes and pods.
- Pulls, builds, commits and pushes OCI/Docker-compatible images.
- Handles container lifecycle operations including creation, start/stop, checkpoint/restore and removal.
- Supports networking, pods and resource isolation.
- Supports rootless container and pod execution.
- Provides a daemonless local management model and REST API.
- Runs on Linux; on macOS and Windows it uses a Podman-managed virtual machine.

## Why and how it is useful

Podman is useful for developers and platform engineers who want a daemonless container workflow with Docker-compatible CLI patterns and rootless execution. Its libpod API and pod abstraction make it suitable for local development, CI and Linux service deployment, while the managed VM path supports use on macOS and Windows.

## Evidence and verification status

- [Canonical upstream README](https://github.com/podman-container-tools/podman/blob/main/README.md)
- [Go module](https://github.com/podman-container-tools/podman/blob/main/go.mod)
- [LICENSE](https://github.com/podman-container-tools/podman/blob/main/LICENSE)
- [Podman project documentation](https://podman.io/docs)
- Verified: canonical repository identity, v6 module path, Go version, OCI/Docker image management, rootless mode, daemonless design, API and Apache-2.0 license.
- **Repository transfer caveat:** The original `containers/podman` path now redirects to `podman-container-tools/podman`. The dossier preserves the original slug in frontmatter but uses the current canonical source and links.
- **Version caveat:** The inspected default branch is a development source tree. Use a signed stable release and check support policy before production rollout; the README says only the newest release is normally supported, with specified LTS exceptions.
- **Platform caveat:** macOS and Windows operation uses a Podman-managed VM, while Linux can run containers directly through the host kernel. These are not identical execution environments.
- Not verified: rootless isolation, storage/network behavior, image compatibility, API parity, runtime performance or production security.
