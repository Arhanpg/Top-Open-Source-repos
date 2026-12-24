# google/boringssl

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/boringssl
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:19:39+00:00

## Project purpose

BoringSSL is a fork of OpenSSL that is designed to meet Google's needs.

## Why this project is used

Mirror of BoringSSL

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, C, Go, Perl, Rust, NASL, Lean, Assembly, Starlark, Python, CMake, Raku, Shell, Linker Script, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: bssl-sys, cel.dev/expr, cloud.google.com/go, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, cloud.google.com/go/monitoring, cloud.google.com/go/storage, filippo.io/edwards25519, github.com/GoogleCloudPlatform/opentelemetry-operations-go/exporter/metric, github.com/GoogleCloudPlatform/opentelemetry-operations-go/internal/resourcemapping, github.com/cespare/xxhash/v2, github.com/cncf/xds/go, github.com/envoyproxy/go-control-plane/envoy, github.com/envoyproxy/protoc-gen-validate, github.com/felixge/httpsnoop, github.com/go-jose/go-jose/v4, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/hexops/gotextdiff, github.com/planetscale/vtprotobuf, github.com/spiffe/go-spiffe/v2, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/detectors/gcp, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/sdk/metric, go.opentelemetry.io/otel/trace, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, google.golang.org/api, google.golang.org/genproto, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf
- Build/package tools: Cargo manifest, CMake configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: rust/bssl-crypto/src/cipher/mod.rs, rust/bssl-crypto/src/lib.rs, rust/bssl-macros/src/lib.rs, rust/bssl-rustls-adapters/src/lib.rs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/boringssl/blob/main/README.md
- README SHA: 39fab2aa6c1392e9330fbdf916fbc29e265700e1
- Manifests: CMakeLists.txt, go.mod, fuzz/CMakeLists.txt, rust/Cargo.toml, rust/CMakeLists.txt, rust/bssl-crypto/Cargo.toml
- Sampled source files: rust/bssl-crypto/src/cipher/mod.rs, rust/bssl-crypto/src/lib.rs, rust/bssl-macros/src/lib.rs, rust/bssl-rustls-adapters/src/lib.rs
- Git tree state: captured
- Evidence fingerprint: 3d8892b1ce1f4cfc673399ce63c593b1b3c232513869928de07cf2af3c8f91ec

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
