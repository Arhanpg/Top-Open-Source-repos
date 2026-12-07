# siemens/cshargextcap

- Company: Siemens
- Account: Siemens
- Repository: https://github.com/siemens/cshargextcap
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-07T02:20:34+00:00

## Project purpose

Containershark ("cshargextcap") is a Wireshark external capture plugin for live capturing the network traffic of containers, pods, and other virtual IP stacks on container hosts, including Siemens Industrial Edge devices. Together with Edgeshark, you capture from any container without preparing or modifying it, straight into your desktop Wireshark on Linux, macOS, and Windows.

## Why this project is used

[Edgeshark] Wireshark extcap plugin for container traffic capture live streaming.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, HTML, NSIS, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Azure/go-ansiterm, github.com/Masterminds/semver/v3, github.com/Microsoft/go-winio, github.com/akavel/rsrc, github.com/cespare/xxhash/v2, github.com/containerd/console, github.com/containerd/containerd/api, github.com/containerd/containerd/v2, github.com/containerd/continuity, github.com/containerd/errdefs, github.com/containerd/errdefs/pkg, github.com/containerd/log, github.com/containerd/log/otel, github.com/containerd/platforms, github.com/containerd/ttrpc, github.com/containerd/typeurl/v2, github.com/cpuguy83/go-md2man/v2, github.com/danieljoos/wincred, github.com/dchest/jsmin, github.com/distribution/reference, github.com/docker/cli, github.com/docker/go-connections, github.com/docker/go-units, github.com/ebitengine/purego, github.com/felixge/httpsnoop, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-task/slim-sprig/v3, github.com/godbus/dbus/v5, github.com/gofrs/flock, github.com/google/go-cmp, github.com/google/pprof, github.com/google/shlex, github.com/google/uuid, github.com/gorilla/websocket, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/in-toto/attestation, github.com/in-toto/in-toto-golang, github.com/inconshreveable/mousetrap, github.com/jezek/xgb, github.com/josephspurrier/goversioninfo, github.com/klauspost/compress, github.com/lmittmann/tint, github.com/moby/buildkit, github.com/moby/docker-image-spec, github.com/moby/go-archive, github.com/moby/locker, github.com/moby/moby/api, github.com/moby/moby/client, github.com/moby/patternmatcher, github.com/moby/sys/sequential, github.com/moby/sys/signal, github.com/moby/sys/user, github.com/moby/sys/userns, github.com/moby/term, github.com/morikuni/aec, github.com/ncruces/zenity, github.com/nfnt/resize, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/pkg/errors, github.com/planetscale/vtprotobuf, github.com/randall77/makefat, github.com/russross/blackfriday/v2, github.com/secure-systems-lab/go-securesystemslib, github.com/shibumi/go-pathspec, github.com/siemens/csharg/v2, github.com/sirupsen/logrus, github.com/spf13/cobra, github.com/spf13/pflag, github.com/tc-hib/go-winres, github.com/tc-hib/winres, github.com/thediveo/clippy, github.com/thediveo/go-plugger/v3, github.com/thediveo/morbyd/v2, github.com/thediveo/nonstd, github.com/thediveo/success, github.com/tonistiigi/fsutil, github.com/tonistiigi/go-csvvalue, github.com/tonistiigi/units, github.com/tonistiigi/vt100, github.com/urfave/cli/v2, github.com/xrash/smetrics, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/contrib/instrumentation/net/http/httptrace/otelhttptrace, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/exporters/otlp/otlptrace, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/trace, go.opentelemetry.io/proto/otlp, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/image, golang.org/x/mod, golang.org/x/net
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/cshargextcap/main.go, cmd/fakeied/main.go, cmd/cshargextcap/doc.go, cmd/cshargextcap/rootcmd.go

## Setup and usage

- Installation: - Windows – amd64 and arm64 installers
- Installation: - Linux – amd64 and arm64 distro packages
- Installation: - macOS – arm64 and amd64 installer/updater script

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/siemens/cshargextcap/blob/main/README.md
- README SHA: c81441f51c9da057a414575ad5eefde1fd557443
- Manifests: go.mod, Makefile, packaging/aur/Dockerfile, packaging/windows/Dockerfile
- Sampled source files: cmd/cshargextcap/main.go, cmd/fakeied/main.go, cmd/cshargextcap/doc.go, cmd/cshargextcap/rootcmd.go
- Git tree state: captured
- Evidence fingerprint: efa59f38bbd41b25b626df3e4425f5bb48ff0933407021989350268be6580c06

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
