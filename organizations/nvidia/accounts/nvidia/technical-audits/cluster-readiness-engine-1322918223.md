# NVIDIA/cluster-readiness-engine

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/cluster-readiness-engine
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T09:00:36+00:00

## Project purpose

New GPU clusters often contain faulty nodes, and those faults surface only under real distributed load. NVCRE is a Kubernetes controller that certifies GPU clusters before production workloads run on them. It runs real training and communication workloads across topology-aware node groups, measures performance, detects hardware failures, and reports every bad node with a reason. Quarantine is left to your platform: NVCRE never cordons, taints, or otherwise modifies a node.

## Why this project is used

NVIDIA Cluster Readiness Engine

## Core features

- A certification catalog with NCCL communication tests and multi-node training workloads: A certification catalog with NCCL communication tests and multi-node training workloads
  - Evidence: README.md#Features
- Platform detection (AWS, GCP, Azure, OCI, Akamai, nscale, TogetherAI, Mistral, Forge, on-prem) and GPU architecture detection (GB200, GB300, Vera Rubin NVL72, H: Platform detection (AWS, GCP, Azure, OCI, Akamai, nscale, TogetherAI, Mistral, Forge, on-prem) and GPU architecture detection (GB200, GB300, Vera Rubin NVL72, H100, H200, B200, B300, A100, L40S, L40, RTX PRO 6000 Blackwell)
  - Evidence: README.md#Features
- AWS RTX PRO 6000 Blackwell (g7e.48xlarge) overlays for NCCL, EFA loopback, Nemotron 5 8B, and WorkloadRun, with eight GPUs and four EFA devices per node (config: AWS RTX PRO 6000 Blackwell (g7e.48xlarge) overlays for NCCL, EFA loopback, Nemotron 5 8B, and WorkloadRun, with eight GPUs and four EFA devices per node (configuration)
  - Evidence: README.md#Features
- Goodput measurement parsed from training logs with configurable LogProfile patterns: Goodput measurement parsed from training logs with configurable LogProfile patterns
  - Evidence: README.md#Features
- Per-bus bandwidth measurement parsed from NCCL logs: Per-bus bandwidth measurement parsed from NCCL logs
  - Evidence: README.md#Features
- Catch which node broke during the test, not just that the test failed, with CEL expressions evaluated against live node state: Catch which node broke during the test, not just that the test failed, with CEL expressions evaluated against live node state
  - Evidence: README.md#Features
- Per-node failure reporting with a reason for every failed node: Per-node failure reporting with a reason for every failed node
  - Evidence: README.md#Features
- Topology-aware node grouping and adaptive fault isolation: Topology-aware node grouping and adaptive fault isolation
  - Evidence: README.md#Features
- Checkpoint restart for training jobs: Checkpoint restart for training jobs
  - Evidence: README.md#Features
- WorkloadRun, a single resource to run a training, NCCL, or custom workload: WorkloadRun, a single resource to run a training, NCCL, or custom workload
  - Evidence: README.md#Features
- The nvcrectl CLI for setup, render, run, report, and cleanup: The nvcrectl CLI for setup, render, run, report, and cleanup
  - Evidence: README.md#Features

## Technology stack

- Languages: Go, Shell, Makefile, Dockerfile, Starlark, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: cel.dev/expr, fern-api, github.com/Masterminds/semver/v3, github.com/antlr4-go/antlr/v4, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/cenkalti/backoff/v5, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/felixge/httpsnoop, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/google/cel-go, github.com/google/gnostic-models, github.com/google/jsonschema-go, github.com/google/pprof, github.com/google/uuid, github.com/gorilla/websocket, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/inconshreveable/mousetrap, github.com/json-iterator/go, github.com/kubeflow/trainer/v2, github.com/kylelemons/godebug, github.com/moby/spdystream, github.com/modelcontextprotocol/go-sdk, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/segmentio/asm, github.com/segmentio/encoding, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stretchr/testify, github.com/x448/float16, github.com/yosida95/uritemplate/v3, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/exporters/otlp/otlptrace, go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/trace, go.opentelemetry.io/proto/otlp, go.uber.org/multierr, go.uber.org/zap, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/exp, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, gomodules.xyz/jsonpatch/v2, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0, k8s.io/api, k8s.io/apiextensions-apiserver, k8s.io/apimachinery, k8s.io/apiserver, k8s.io/client-go, k8s.io/component-base, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/streaming, k8s.io/utils
- Build/package tools: Docker build configuration, Go module manifest, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/manager/main.go, cmd/nvcrectl/main.go, cmd/integration/deadline_test.go, cmd/integration/deletion_wait_test.go

## Setup and usage

- Quickstart: For complete prerequisites, installation, a first run, and cleanup, see
- Quickstart: Your first certification.
- Quickstart: **0. Check the cluster**
- Quickstart: NVCRE requires the NVIDIA GPU Operator and, with the default metrics settings,
- Quickstart: the Prometheus Operator CRDs that serve monitoring.coreos.com/v1; GB200 and
- Quickstart: GB300 catalog entries also require the NVIDIA DRA driver for ComputeDomain
- Quickstart: resources. The diagnostics/dcgm-level4 category additionally requires the
- Quickstart: standalone DCGM service, which the GPU Operator creates only when

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/cluster-readiness-engine/blob/main/README.md
- README SHA: 5c2c63b3f7a36912f2f9328e8cc6fb13433c3e43
- Manifests: Dockerfile, go.mod, Makefile, fern/package.json, images/cutlass-gemm/Dockerfile, test/uat/mokka/gemm-stub/Dockerfile
- Sampled source files: cmd/manager/main.go, cmd/nvcrectl/main.go, cmd/integration/deadline_test.go, cmd/integration/deletion_wait_test.go
- Git tree state: captured
- Evidence fingerprint: 10ed4360f0d3e05fa864d5ed01a2fa266f6d34ed0283e822b218954c8c7cc800

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
