# siemens/turtlefinder

- Company: Siemens
- Account: Siemens
- Repository: https://github.com/siemens/turtlefinder
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:31:54+00:00

## Project purpose

> 🐢🐘 ["Turtles all the way down" > (Wikipedia)](https://en.wikipedia.org/wiki/Turtles_all_the_way_down)

## Why this project is used

reusable container engine discovery, not only for Edgeshark

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Azure/go-ansiterm, github.com/Masterminds/semver/v3, github.com/Microsoft/go-winio, github.com/Microsoft/hcsshim, github.com/cenkalti/backoff/v4, github.com/cespare/xxhash/v2, github.com/containerd/cgroups/v3, github.com/containerd/console, github.com/containerd/containerd/api, github.com/containerd/containerd/v2, github.com/containerd/continuity, github.com/containerd/errdefs, github.com/containerd/errdefs/pkg, github.com/containerd/fifo, github.com/containerd/log, github.com/containerd/log/otel, github.com/containerd/platforms, github.com/containerd/plugin, github.com/containerd/ttrpc, github.com/containerd/typeurl/v2, github.com/distribution/reference, github.com/docker/cli, github.com/docker/go-connections, github.com/docker/go-units, github.com/felixge/httpsnoop, github.com/gammazero/deque, github.com/gammazero/workerpool, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-task/slim-sprig/v3, github.com/gofrs/flock, github.com/google/go-cmp, github.com/google/pprof, github.com/google/shlex, github.com/google/uuid, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/in-toto/attestation, github.com/in-toto/in-toto-golang, github.com/klauspost/compress, github.com/moby/buildkit, github.com/moby/docker-image-spec, github.com/moby/go-archive, github.com/moby/locker, github.com/moby/moby/api, github.com/moby/moby/client, github.com/moby/patternmatcher, github.com/moby/sys/mountinfo, github.com/moby/sys/sequential, github.com/moby/sys/signal, github.com/moby/sys/user, github.com/moby/sys/userns, github.com/moby/term, github.com/morikuni/aec, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/opencontainers/runtime-spec, github.com/pkg/errors, github.com/planetscale/vtprotobuf, github.com/secure-systems-lab/go-securesystemslib, github.com/shibumi/go-pathspec, github.com/sirupsen/logrus, github.com/thediveo/cpus, github.com/thediveo/faf, github.com/thediveo/fdooze, github.com/thediveo/go-mntinfo, github.com/thediveo/go-plugger/v3, github.com/thediveo/ioctl, github.com/thediveo/lxkns, github.com/thediveo/morbyd/v2, github.com/thediveo/nonstd, github.com/thediveo/procfsroot, github.com/thediveo/safe, github.com/thediveo/success, github.com/thediveo/testily, github.com/thediveo/whalewatcher/v2, github.com/tonistiigi/fsutil, github.com/tonistiigi/go-csvvalue, github.com/tonistiigi/units, github.com/tonistiigi/vt100, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/contrib/instrumentation/net/http/httptrace/otelhttptrace, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/exporters/otlp/otlptrace, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/trace, go.opentelemetry.io/proto/otlp, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/mod, golang.org/x/net, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/time
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .devcontainer/systemd/install.sh, activator/all/all.go, activator/all/doc.go, activator/doc.go

## Setup and usage

- Usage: One to ~~Bind~~ Find Them All: Simply create a _single_ turtlefinder. No need to create individual
- Usage: One to ~~Bind~~ Find Them All: “containerizers” (lxkns' word for things
- Usage: One to ~~Bind~~ Find Them All: that discover the current container workload of an container engine) and then
- Usage: One to ~~Bind~~ Find Them All: stitching them together, such as when dealing with Docker and containerd
- Usage: One to ~~Bind~~ Find Them All: enginectx, cancel := context.WithCancel(context.Background())
- Usage: One to ~~Bind~~ Find Them All: containerizer := turtlefinder.New(
- Usage: One to ~~Bind~~ Find Them All: func() context.Context { return enginectx },
- Usage: One to ~~Bind~~ Find Them All: Whenever a turtlefinder finds a new container engine process, it tries to talk

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/siemens/turtlefinder/blob/main/README.md
- README SHA: 008b2f18152f8efa3031dc771c981acdbf6a6740
- Manifests: go.mod, .devcontainer/systemd/Dockerfile, _test/pind/Dockerfile, detector/containerd/_test/kindisch/Dockerfile, detector/crio/_test/kindisch/Dockerfile
- Sampled source files: .devcontainer/systemd/install.sh, activator/all/all.go, activator/all/doc.go, activator/doc.go
- Git tree state: captured
- Evidence fingerprint: 76d50a4dc4aaa08cd8b45a6ef54117ba82aeaef745ced1d9962f18ff1270c870

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
