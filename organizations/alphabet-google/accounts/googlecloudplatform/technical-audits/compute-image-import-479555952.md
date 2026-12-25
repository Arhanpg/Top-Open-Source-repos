# GoogleCloudPlatform/compute-image-import

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/compute-image-import
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:06:52+00:00

## Project purpose

This repository contains various tools for managing disk images on Google Compute Engine using Daisy.

## Why this project is used

This repository contains various tools for managing disk images on Google Compute Engine using Daisy.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Python, Shell, PowerShell, HCL, Batchfile, Dockerfile, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: cel.dev/expr, cloud.google.com/go, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, cloud.google.com/go/logging, cloud.google.com/go/longrunning, cloud.google.com/go/monitoring, cloud.google.com/go/storage, cos.googlesource.com/cos/tools.git, github.com/GoogleCloudPlatform/compute-daisy, github.com/GoogleCloudPlatform/compute-image-import/cli_tools, github.com/GoogleCloudPlatform/compute-image-import/common, github.com/GoogleCloudPlatform/compute-image-import/go/e2e_test_utils, github.com/GoogleCloudPlatform/compute-image-import/proto/go, github.com/GoogleCloudPlatform/guest-logging-go, github.com/GoogleCloudPlatform/opentelemetry-operations-go/detectors/gcp, github.com/GoogleCloudPlatform/opentelemetry-operations-go/exporter/metric, github.com/GoogleCloudPlatform/opentelemetry-operations-go/internal/resourcemapping, github.com/GoogleCloudPlatform/osconfig, github.com/StackExchange/wmi, github.com/aws/aws-sdk-go, github.com/cenkalti/backoff/v4, github.com/census-instrumentation/opencensus-proto, github.com/cespare/xxhash/v2, github.com/cncf/xds/go, github.com/davecgh/go-spew, github.com/dustin/go-humanize, github.com/envoyproxy/go-control-plane, github.com/envoyproxy/protoc-gen-validate, github.com/felixge/httpsnoop, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-ole/go-ole, github.com/go-playground/locales, github.com/go-playground/universal-translator, github.com/go-playground/validator/v10, github.com/golang/glog, github.com/golang/groupcache, github.com/golang/mock, github.com/golang/protobuf, github.com/google/go-cmp, github.com/google/logger, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/jmespath/go-jmespath, github.com/julienschmidt/httprouter, github.com/klauspost/compress, github.com/leodido/go-urn, github.com/minio/highwayhash, github.com/pkg/errors, github.com/planetscale/vtprotobuf, github.com/pmezard/go-difflib, github.com/sirupsen/logrus, github.com/stretchr/testify, github.com/vmware/govmomi, go.chromium.org/luci, go.opencensus.io, go.opentelemetry.io/contrib/detectors/gcp, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/sdk/metric, go.opentelemetry.io/otel/trace, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/time, google.golang.org/api, google.golang.org/genproto, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/grpc/stats/opentelemetry, google.golang.org/protobuf, gopkg.in/yaml.v3
- Build/package tools: Go module manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: daisy_workflows/image_import/inspection/src/boot_inspect/cli.py, cli_tools/gce_onestep_image_import/main.go, cli_tools/gce_ovf_export/main.go, cli_tools/gce_ovf_import/main.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/compute-image-import/blob/main/README.md
- README SHA: added3102f98c63bd6784bcf0f185b74bbe34bbe
- Manifests: cli_tools/go.mod, cli_tools_tests/go.mod, common/go.mod, daisy_workflows/linux_common/pyproject.toml, daisy_workflows/linux_common/setup.py, go/e2e_test_utils/go.mod
- Sampled source files: daisy_workflows/image_import/inspection/src/boot_inspect/cli.py, cli_tools/gce_onestep_image_import/main.go, cli_tools/gce_ovf_export/main.go, cli_tools/gce_ovf_import/main.go
- Git tree state: captured
- Evidence fingerprint: 48328d1a6d03847137e504bfe87c4e9541bb18d2e7a48e89c9eadbaae2296a4a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
