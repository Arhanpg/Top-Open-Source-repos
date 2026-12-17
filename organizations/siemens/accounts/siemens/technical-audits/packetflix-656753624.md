# siemens/packetflix

- Company: Siemens
- Account: Siemens
- Repository: https://github.com/siemens/packetflix
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T01:34:02+00:00

## Project purpose

> **Finally! Container "binge watching" live _packet_ streams for > Wireshark(nado) nerds!**

## Why this project is used

[Edgeshark] container "binge watching" live packet streams for Wireshark(nado) nerds!

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Dockerfile, Makefile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Masterminds/semver/v3, github.com/Microsoft/go-winio, github.com/Microsoft/hcsshim, github.com/cenkalti/backoff/v4, github.com/cespare/xxhash/v2, github.com/containerd/cgroups/v3, github.com/containerd/containerd/api, github.com/containerd/containerd/v2, github.com/containerd/continuity, github.com/containerd/errdefs, github.com/containerd/errdefs/pkg, github.com/containerd/fifo, github.com/containerd/log, github.com/containerd/log/otel, github.com/containerd/platforms, github.com/containerd/plugin, github.com/containerd/ttrpc, github.com/containerd/typeurl/v2, github.com/distribution/reference, github.com/dustinkirkland/golang-petname, github.com/felixge/httpsnoop, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-task/slim-sprig/v3, github.com/google/go-cmp, github.com/google/pprof, github.com/google/uuid, github.com/gorilla/websocket, github.com/inconshreveable/mousetrap, github.com/klauspost/compress, github.com/lmittmann/tint, github.com/moby/locker, github.com/moby/sys/mountinfo, github.com/moby/sys/signal, github.com/moby/sys/user, github.com/moby/sys/userns, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/opencontainers/runtime-spec, github.com/pkg/errors, github.com/siemens/csharg/v2, github.com/sirupsen/logrus, github.com/spf13/cobra, github.com/spf13/pflag, github.com/thediveo/caps/v2, github.com/thediveo/clippy, github.com/thediveo/cpus, github.com/thediveo/faf, github.com/thediveo/fdooze, github.com/thediveo/go-mntinfo, github.com/thediveo/go-plugger/v3, github.com/thediveo/ioctl, github.com/thediveo/lxkns, github.com/thediveo/nonstd, github.com/thediveo/procfsroot, github.com/thediveo/safe, github.com/thediveo/spacetest, github.com/thediveo/success, github.com/thediveo/testily, github.com/thediveo/whalewatcher/v2, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/trace, go.yaml.in/yaml/v3, golang.org/x/mod, golang.org/x/net, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/tools, google.golang.org/genproto/googleapis/rpc, google.golang.org/protobuf, gopkg.in/yaml.v3, k8s.io/cri-api
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/packetflix/main.go, cmd/cli/discovery/discovery.go, cmd/cli/discovery/discovery_test.go, cmd/cli/discovery/doc.go

## Setup and usage

- Quick Start: We provide multi-architecture Docker images for linux/amd64 and linux/arm64.
- Quick Start: First, ensure that you have the Docker _compose_ plugin v2 installed. For Debian
- Quick Start: users it is strongly recommended to install docker-ce instead of docker.io
- Quick Start: packages, as these are updated on a regular basis.
- Quick Start: wget -q --no-cache -O - \
- Quick Start: https://github.com/siemens/edgeshark/raw/main/deployments/wget/docker-compose.yaml \
- Quick Start: | docker compose -f - up
- Quick Start: Finally, visit http://localhost:5001 and start looking around Linux kernel

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/siemens/packetflix/blob/main/README.md
- README SHA: 1ca86fe611097392e9e482d22b1091b8422a1c1b
- Manifests: go.mod, Makefile, deployments/packetflix/Dockerfile
- Sampled source files: cmd/packetflix/main.go, cmd/cli/discovery/discovery.go, cmd/cli/discovery/discovery_test.go, cmd/cli/discovery/doc.go
- Git tree state: captured
- Evidence fingerprint: 5a7f8257e9745596380423befd23cf96678cd4f07ba2b69c0397cfefb92cd276

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
