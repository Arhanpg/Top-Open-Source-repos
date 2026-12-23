# GoogleCloudPlatform/cloud-image-tests

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-image-tests
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T09:13:15+00:00

## Project purpose

The **Cloud Image Tests** are a testing framework and a set of test suites used for testing GCE Images.

## Why this project is used

A testing framework and a set of test suites used for testing GCE Images.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, PowerShell, Shell, Dockerfile, Assembly
- Frameworks/libraries: Unknown / not established
- Dependency names: cel.dev/expr, cloud.google.com/go, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, cloud.google.com/go/logging, cloud.google.com/go/longrunning, cloud.google.com/go/monitoring, cloud.google.com/go/osconfig, cloud.google.com/go/oslogin, cloud.google.com/go/secretmanager, cloud.google.com/go/storage, github.com/GoogleCloudPlatform/compute-daisy, github.com/GoogleCloudPlatform/opentelemetry-operations-go/exporter/metric, github.com/GoogleCloudPlatform/opentelemetry-operations-go/internal/resourcemapping, github.com/cespare/xxhash/v2, github.com/cncf/xds/go, github.com/envoyproxy/go-control-plane/envoy, github.com/envoyproxy/protoc-gen-validate, github.com/felixge/httpsnoop, github.com/go-jose/go-jose/v4, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/google/go-cmp, github.com/google/go-configfs-tsm, github.com/google/go-sev-guest, github.com/google/go-tdx-guest, github.com/google/logger, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/jstemmer/go-junit-report/v2, github.com/planetscale/vtprotobuf, github.com/spiffe/go-spiffe/v2, github.com/xlzd/gotp, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/detectors/gcp, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/sdk/metric, go.opentelemetry.io/otel/trace, go.uber.org/multierr, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/time, google.golang.org/api, google.golang.org/genproto, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/ini.v1, gopkg.in/yaml.v3
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/manager/main.go, cmd/wrapper/main.go, cmd/manager/genworkflow_test.sh, cmd/manager/main_test.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-image-tests/blob/main/README.md
- README SHA: 20804a233378415961a956b97040500dff1e9056
- Manifests: Dockerfile, go.mod
- Sampled source files: cmd/manager/main.go, cmd/wrapper/main.go, cmd/manager/genworkflow_test.sh, cmd/manager/main_test.go
- Git tree state: captured
- Evidence fingerprint: 67e2adc60c2d15f6f2e648353dbc2638c07b7723f183d5918a9ebf03be7ff658

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
