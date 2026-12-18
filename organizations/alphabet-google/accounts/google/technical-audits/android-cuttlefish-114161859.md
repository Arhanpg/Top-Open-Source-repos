# google/android-cuttlefish

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/android-cuttlefish
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T23:56:22+00:00

## Project purpose

This repository holds supporting tools that prepare a host to boot Cuttlefish, a configurable Android Virtual Device (AVD) that targets both locally hosted Linux x86/arm64 and remotely hosted Google Compute Engine (GCE) instances rather than physical hardware.

## Why this project is used

Cuttlefish host support debian package.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, C, Starlark, Go, Rust, Shell, JavaScript, TypeScript, HTML, Python, CSS, Makefile, SCSS, Dockerfile, GLSL, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, github.com/bazelbuild/rules_go, github.com/cenkalti/backoff/v4, github.com/cespare/xxhash/v2, github.com/felixge/httpsnoop, github.com/gabriel-vasile/mimetype, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-playground/locales, github.com/go-playground/universal-translator, github.com/go-playground/validator/v10, github.com/google/android-cuttlefish/frontend/src/host_orchestrator, github.com/google/android-cuttlefish/frontend/src/libhoclient, github.com/google/android-cuttlefish/frontend/src/liboperator, github.com/google/btree, github.com/google/go-cmp, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/gorilla/mux, github.com/gorilla/websocket, github.com/leodido/go-urn, github.com/pion/datachannel, github.com/pion/dtls/v3, github.com/pion/ice/v4, github.com/pion/interceptor, github.com/pion/logging, github.com/pion/mdns/v2, github.com/pion/randutil, github.com/pion/rtcp, github.com/pion/rtp, github.com/pion/sctp, github.com/pion/sdp/v3, github.com/pion/srtp/v3, github.com/pion/stun/v4, github.com/pion/transport/v5, github.com/pion/turn/v5, github.com/pion/webrtc/v4, github.com/stretchr/testify, github.com/wlynxg/anet, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/trace, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/text, golang.org/x/time, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: base/cvd/cuttlefish/host/commands/append_squashfs_overlay/src/main.rs, base/cvd/cuttlefish/host/commands/vhost_user_input/src/main.rs, base/cvd/cuttlefish/host/commands/vhost_user_media/emulated_camera/src/controls/mod.rs, base/cvd/cuttlefish/host/commands/vhost_user_media/emulated_camera/src/lib.rs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/android-cuttlefish/blob/main/README.md
- README SHA: 79868c19221057f4ddacd6c280de68ecddad9d8a
- Manifests: e2etests/go.mod, tools/baseimage/go.mod, base/cvd/host_tests/go.mod, container/src/podcvd/go.mod, frontend/src/host_orchestrator/go.mod, frontend/src/libhoclient/go.mod
- Sampled source files: base/cvd/cuttlefish/host/commands/append_squashfs_overlay/src/main.rs, base/cvd/cuttlefish/host/commands/vhost_user_input/src/main.rs, base/cvd/cuttlefish/host/commands/vhost_user_media/emulated_camera/src/controls/mod.rs, base/cvd/cuttlefish/host/commands/vhost_user_media/emulated_camera/src/lib.rs
- Git tree state: captured
- Evidence fingerprint: 0aa51fc7148184bb1c7d12a2b75879d984c8f0b3fae076a5ea2e7312b4eebcb0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
