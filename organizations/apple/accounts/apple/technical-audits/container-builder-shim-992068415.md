# apple/container-builder-shim

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/container-builder-shim
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-29T09:24:23+00:00

## Project purpose

**container-builder-shim** is a lightweight bridge that connects BuildKit's session protocol with containerization's Build API. It enables compatibility between BuildKit (the build engine behind Docker) and containerization by translating messages and file transfers between their respective APIs.

## Why this project is used

Shim for connecting Swift host code to BuildKit running in a container.

## Core features

- **Protocol Translation:**: **Protocol Translation:**
  - Evidence: README.md#What It Does
- Translates session protocol messages from BuildKit into requests understood by containerization.: Translates session protocol messages from BuildKit into requests understood by containerization.
  - Evidence: README.md#What It Does
- **Session Management:**: **Session Management:**
  - Evidence: README.md#What It Does
- Handles file synchronization, image resolution, build output streaming, and caching.: Handles file synchronization, image resolution, build output streaming, and caching.
  - Evidence: README.md#What It Does

## Technology stack

- Languages: Go, Makefile, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: codespell, github.com/Microsoft/go-winio, github.com/Microsoft/hcsshim, github.com/agext/levenshtein, github.com/cespare/xxhash/v2, github.com/containerd/console, github.com/containerd/containerd, github.com/containerd/containerd/api, github.com/containerd/containerd/v2, github.com/containerd/continuity, github.com/containerd/errdefs, github.com/containerd/errdefs/pkg, github.com/containerd/log, github.com/containerd/log/otel, github.com/containerd/platforms, github.com/containerd/ttrpc, github.com/containerd/typeurl/v2, github.com/distribution/reference, github.com/docker/cli, github.com/docker/docker-credential-helpers, github.com/docker/go-units, github.com/felixge/httpsnoop, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/gofrs/flock, github.com/google/shlex, github.com/google/uuid, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/hashicorp/go-cleanhttp, github.com/in-toto/attestation, github.com/in-toto/in-toto-golang, github.com/inconshreveable/mousetrap, github.com/klauspost/compress, github.com/mdlayher/socket, github.com/mdlayher/vsock, github.com/moby/buildkit, github.com/moby/docker-image-spec, github.com/moby/go-archive, github.com/moby/locker, github.com/moby/patternmatcher, github.com/moby/sys/signal, github.com/morikuni/aec, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/pelletier/go-toml/v2, github.com/pkg/errors, github.com/planetscale/vtprotobuf, github.com/secure-systems-lab/go-securesystemslib, github.com/shibumi/go-pathspec, github.com/sirupsen/logrus, github.com/spf13/cobra, github.com/spf13/pflag, github.com/tonistiigi/dchapes-mode, github.com/tonistiigi/fsutil, github.com/tonistiigi/go-csvvalue, github.com/tonistiigi/units, github.com/tonistiigi/vt100, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/contrib/instrumentation/net/http/httptrace/otelhttptrace, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/exporters/otlp/otlptrace, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/trace, go.opentelemetry.io/proto/otlp, golang.org/x/crypto, golang.org/x/net, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/time, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf
- Build/package tools: Docker build configuration, Go module manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, pkg/api/Builder.pb.go, pkg/api/Builder_grpc.pb.go, pkg/buildkit/buildkit.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/apple/container-builder-shim/blob/main/README.md
- README SHA: 79229abdbb08d27d1ad4d7f7b8ae560a4fee7766
- Manifests: Dockerfile, go.mod, Makefile, vendor/go.opentelemetry.io/otel/Makefile, vendor/go.opentelemetry.io/otel/requirements.txt, vendor/google.golang.org/grpc/Makefile
- Sampled source files: main.go, pkg/api/Builder.pb.go, pkg/api/Builder_grpc.pb.go, pkg/buildkit/buildkit.go
- Git tree state: captured
- Evidence fingerprint: be34a5c8d6f93c43ee91b5f774c1e8f4326c4532e121dccb1b438aee862dd685

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
