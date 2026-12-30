# google/container-explorer

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/container-explorer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T21:15:59+00:00

## Project purpose

**Container Explorer** (built as ce) is a standalone Go utility for exploring, analyzing, and performing forensics on container runtimes (such as **containerd**, **Docker**, and **Podman**).

## Why this project is used

**Container Explorer** (built as ce) is a standalone Go utility for exploring, analyzing, and performing forensics on container runtimes (such as **containerd**, **Docker**, and **Podman**).

## Core features

- **Offline Forensics**: Analyze container configurations and filesystems without needing container: **Offline Forensics**: Analyze container configurations and filesystems without needing container
  - Evidence: README.md#Key Features
- **Multi-Runtime Support**: Auto-detects and supports **containerd** (Bbolt DB), **Docker** (JSON: **Multi-Runtime Support**: Auto-detects and supports **containerd** (Bbolt DB), **Docker** (JSON
  - Evidence: README.md#Key Features
- **Disk Image Analysis**: Point the tool to a mounted offline root filesystem (--image-root): **Disk Image Analysis**: Point the tool to a mounted offline root filesystem (--image-root)
  - Evidence: README.md#Key Features
- **Filesystem Mounting**: Mount container filesystems (OverlayFS merged view) locally to inspect,: **Filesystem Mounting**: Mount container filesystems (OverlayFS merged view) locally to inspect,
  - Evidence: README.md#Key Features
- **Drift Detection**: Detect filesystem drift (modified, added, deleted, or executable files): **Drift Detection**: Detect filesystem drift (modified, added, deleted, or executable files)
  - Evidence: README.md#Key Features
- **Container Exporting**: Export container filesystems as raw disk images (.raw) or tar archives: **Container Exporting**: Export container filesystems as raw disk images (.raw) or tar archives
  - Evidence: README.md#Key Features
- **Kubernetes Awareness**: Filter out or isolate Kubernetes infrastructure/support containers: **Kubernetes Awareness**: Filter out or isolate Kubernetes infrastructure/support containers
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Go, Shell, Roff, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/BurntSushi/toml, github.com/Microsoft/go-winio, github.com/Microsoft/hcsshim, github.com/containerd/cgroups/v3, github.com/containerd/containerd, github.com/containerd/containerd/api, github.com/containerd/containerd/v2, github.com/containerd/continuity, github.com/containerd/errdefs, github.com/containerd/errdefs/pkg, github.com/containerd/log, github.com/containerd/platforms, github.com/containerd/ttrpc, github.com/containerd/typeurl/v2, github.com/cpuguy83/go-md2man/v2, github.com/docker/go-units, github.com/gogo/protobuf, github.com/golang/groupcache, github.com/google/go-cmp, github.com/klauspost/compress, github.com/kr/text, github.com/mattn/go-sqlite3, github.com/moby/sys/capability, github.com/moby/sys/mountinfo, github.com/moby/sys/user, github.com/moby/sys/userns, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/opencontainers/runtime-spec, github.com/pkg/errors, github.com/prometheus/procfs, github.com/russross/blackfriday/v2, github.com/sirupsen/logrus, github.com/urfave/cli, go.etcd.io/bbolt, go.opencensus.io, go.podman.io/storage, golang.org/x/net, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, google.golang.org/genproto, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/yaml.v3
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/main.go, cmd/commands/commands_test.go, cmd/commands/drift.go, cmd/commands/env.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations & Feature Matrix: Because Container Explorer operates as an offline forensic tool by reading filesystem stores directly, support for specific operations varies across container engines depending on database types and implementation status.
- Limitations & Feature Matrix: | Feature / Command | containerd | Docker | Podman |
- Limitations & Feature Matrix: | :--- | :--- | :--- | :--- |
- Limitations & Feature Matrix: | **list namespaces** | ✅ Supported | ❌ Not implemented (returns empty) | ❌ Not implemented (returns empty) |
- Limitations & Feature Matrix: | **list containers** | ✅ Supported | ✅ Supported | ✅ Supported |
- Limitations & Feature Matrix: | **list images** | ✅ Supported | ✅ Supported | ✅ Supported |
- Limitations & Feature Matrix: | **list contents** | ✅ Supported | ❌ Not implemented (stubbed) | ❌ Not implemented (stubbed) |
- Limitations & Feature Matrix: | **list snapshots** | ✅ Supported | ❌ Not implemented (stubbed) | ❌ Not implemented (stubbed) |

## Evidence and provenance

- README: https://github.com/google/container-explorer/blob/main/README.md
- README SHA: c7d0d3fa0dad5f97d9eb16a4ef747247ac6d600d
- Manifests: go.mod, dev/docker/Dockerfile
- Sampled source files: cmd/main.go, cmd/commands/commands_test.go, cmd/commands/drift.go, cmd/commands/env.go
- Git tree state: captured
- Evidence fingerprint: 80a927af46b1605f4544126eef60428bcb647a2fccb996f980412254a66b8460

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
