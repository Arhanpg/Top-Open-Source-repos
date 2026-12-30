# NVIDIA/libnvidia-container

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/libnvidia-container
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:51:24+00:00

## Project purpose

This repository provides a library and a simple CLI utility to automatically configure GNU/Linux containers leveraging NVIDIA hardware.\ The implementation relies on kernel primitives and is designed to be agnostic of the container runtime.

## Why this project is used

NVIDIA container runtime library

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, Makefile, Shell, Go, RPC, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/cilium/ebpf, github.com/davecgh/go-spew, github.com/go-logr/logr, github.com/golang/groupcache, github.com/google/licenseclassifier/v2, github.com/google/uuid, github.com/inconshreveable/mousetrap, github.com/opencontainers/runtime-spec, github.com/otiai10/copy, github.com/sergi/go-diff, github.com/sirupsen/logrus, github.com/spf13/cobra, github.com/spf13/pflag, go.opencensus.io, golang.org/x/mod, golang.org/x/net, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/tools, k8s.io/klog/v2
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/cli/main.c, src/nvcgo/main.go, src/cgroup.c, src/cgroup.h

## Setup and usage

- Alternatively in order to customize the installation paths: DESTDIR=/path/to/root make install prefix=/usr

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/libnvidia-container/blob/main/README.md
- README SHA: 08435ec7721de74b068ad8c1c6ff9bc0e4385409
- Manifests: Makefile, deployments/devel/Dockerfile, deployments/devel/go.mod, src/nvcgo/go.mod, src/nvcgo/Makefile, src/nvcgo/vendor/github.com/cilium/ebpf/Makefile
- Sampled source files: src/cli/main.c, src/nvcgo/main.go, src/cgroup.c, src/cgroup.h
- Git tree state: captured
- Evidence fingerprint: 242c71c113b4ebda5a728c8035fb00fc7a5dff7c972f124a71a45ba08276e242

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
