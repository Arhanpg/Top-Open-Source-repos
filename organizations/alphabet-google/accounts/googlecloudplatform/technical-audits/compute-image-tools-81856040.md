# GoogleCloudPlatform/compute-image-tools

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/compute-image-tools
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:09:32+00:00

## Project purpose

Tools for building, testing, releasing, and upgrading Google Compute Engine images.

## Why this project is used

Tools and scripts for Google Compute Engine images.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, PowerShell, Python, Shell, Batchfile, Dockerfile, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: cel.dev/expr, cloud.google.com/go, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, cloud.google.com/go/logging, cloud.google.com/go/longrunning, cloud.google.com/go/monitoring, cloud.google.com/go/osconfig, cloud.google.com/go/storage, github.com/GoogleCloudPlatform/cloud-image-tests, github.com/GoogleCloudPlatform/compute-daisy, github.com/GoogleCloudPlatform/compute-image-tools/cli_tools, github.com/GoogleCloudPlatform/compute-image-tools/common, github.com/GoogleCloudPlatform/compute-image-tools/go/e2e_test_utils, github.com/GoogleCloudPlatform/compute-image-tools/proto/go, github.com/GoogleCloudPlatform/opentelemetry-operations-go/exporter/metric, github.com/GoogleCloudPlatform/opentelemetry-operations-go/internal/resourcemapping, github.com/cenkalti/backoff/v4, github.com/cespare/xxhash/v2, github.com/cncf/xds/go, github.com/dustin/go-humanize, github.com/envoyproxy/go-control-plane/envoy, github.com/envoyproxy/protoc-gen-validate, github.com/felixge/httpsnoop, github.com/gabriel-vasile/mimetype, github.com/go-jose/go-jose/v4, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-ole/go-ole, github.com/go-playground/locales, github.com/go-playground/universal-translator, github.com/go-playground/validator/v10, github.com/golang/mock, github.com/google/go-cmp, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/klauspost/compress, github.com/klauspost/pgzip, github.com/leodido/go-urn, github.com/minio/highwayhash, github.com/planetscale/vtprotobuf, github.com/spiffe/go-spiffe/v2, github.com/stretchr/testify, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/detectors/gcp, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/sdk/metric, go.opentelemetry.io/otel/trace, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/time, google.golang.org/api, google.golang.org/genproto, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cleanerupper_container/main.go, cli_tools/diagnostics/main.go, cli_tools_tests/e2e/gce_windows_upgrade/main.go, gce_export/main.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/compute-image-tools/blob/master/README.md
- README SHA: 4f9eb807228f5e450ae58ac3c828ae28cd6805c0
- Manifests: cleanerupper_container/Dockerfile, cleanerupper_container/go.mod, cli_tools/go.mod, cli_tools_tests/go.mod, common/go.mod, gce_export/go.mod
- Sampled source files: cleanerupper_container/main.go, cli_tools/diagnostics/main.go, cli_tools_tests/e2e/gce_windows_upgrade/main.go, gce_export/main.go
- Git tree state: captured
- Evidence fingerprint: 7bd72c280ef265e7b9bdf40d8874e59e37874104b7f72c676c49847a98f28fd2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
