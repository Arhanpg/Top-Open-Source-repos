# NVIDIA/nvidia-container-toolkit

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/nvidia-container-toolkit
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:41:17+00:00

## Project purpose

The NVIDIA Container Toolkit allows users to build and run GPU-accelerated containers. The toolkit includes a container runtime library and utilities to automatically configure containers to leverage NVIDIA GPUs.

## Why this project is used

Build and run containers leveraging NVIDIA GPUs

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, C, Makefile, Dockerfile, SmPL
- Frameworks/libraries: Unknown / not established
- Dependency names: cyphar.com/go-pathrs, github.com/Masterminds/semver/v3, github.com/NVIDIA/go-nvlib, github.com/NVIDIA/go-nvml, github.com/containerd/log, github.com/containerd/nri, github.com/containerd/ttrpc, github.com/cyphar/filepath-securejoin, github.com/fsnotify/fsnotify, github.com/go-logr/logr, github.com/go-task/slim-sprig/v3, github.com/google/go-cmp, github.com/google/pprof, github.com/google/uuid, github.com/knqyf263/go-plugin, github.com/moby/sys/devices, github.com/moby/sys/mountinfo, github.com/moby/sys/reexec, github.com/moby/sys/symlink, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/opencontainers/cgroups, github.com/opencontainers/runc, github.com/opencontainers/runtime-spec, github.com/pelletier/go-toml, github.com/prometheus/procfs, github.com/sirupsen/logrus, github.com/stretchr/testify, github.com/tetratelabs/wazero, github.com/urfave/cli-altsrc/v3, github.com/urfave/cli/v3, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/mod, golang.org/x/net, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/tools, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, tags.cncf.io/container-device-interface, tags.cncf.io/container-device-interface/specs-go
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/nvidia-cdi-hook/main.go, cmd/nvidia-container-runtime-hook/main.go, cmd/nvidia-container-runtime.cdi/main.go, cmd/nvidia-container-runtime.legacy/main.go

## Setup and usage

- Getting Started: **Make sure you have installed the NVIDIA driver for your Linux Distribution**
- Getting Started: **Note that you do not need to install the CUDA Toolkit on the host system, but the NVIDIA driver needs to be installed**
- Getting Started: For instructions on getting started with the NVIDIA Container Toolkit, refer to the installation guide.
- Usage: The user guide provides information on the configuration and command line options available when running GPU containers with Docker.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/nvidia-container-toolkit/blob/main/README.md
- README SHA: 28f495e38d1c3ad5dfa6d5ab13cd319eb23bf92e
- Manifests: go.mod, Makefile, testdata/go.mod, tests/go.mod, deployments/container/Dockerfile, deployments/container/Makefile
- Sampled source files: cmd/nvidia-cdi-hook/main.go, cmd/nvidia-container-runtime-hook/main.go, cmd/nvidia-container-runtime.cdi/main.go, cmd/nvidia-container-runtime.legacy/main.go
- Git tree state: captured
- Evidence fingerprint: 8c36237a18ade4f97922545322ce1a294f1978d1a8425d5d6853d672cc386d8f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
