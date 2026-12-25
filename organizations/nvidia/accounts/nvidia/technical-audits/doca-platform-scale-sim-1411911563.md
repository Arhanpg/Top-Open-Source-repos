# NVIDIA/doca-platform-scale-sim

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/doca-platform-scale-sim
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:23:01+00:00

## Project purpose

Simulate fleets of NVIDIA BlueField DPUs on Kubernetes, so the DOCA Platform Framework (DPF) can be tested at scale without the hardware.

## Why this project is used

Simulate fleets of NVIDIA BlueField DPUs on Kubernetes, so the DOCA Platform Framework (DPF) can be tested at scale without the hardware.

## Core features

- Batched rollout, with failed instances replaced automatically.: Batched rollout, with failed instances replaced automatically.
  - Evidence: README.md#Features
- BlueField-3 and BlueField-4 device types.: BlueField-3 and BlueField-4 device types.
  - Evidence: README.md#Features
- Configurable power-on firmware versions (BMC, ERoT, UEFI, NIC), to drive: Configurable power-on firmware versions (BMC, ERoT, UEFI, NIC), to drive
  - Evidence: README.md#Features
- Per-operation Redfish response delays, to mimic slow BMCs.: Per-operation Redfish response delays, to mimic slow BMCs.
  - Evidence: README.md#Features
- Mock reboot methods: NoAction, PowerCycle, SLR.: Mock reboot methods: NoAction, PowerCycle, SLR.
  - Evidence: README.md#Features
- Node selectors and tolerations to choose which cluster nodes run the guest: Node selectors and tolerations to choose which cluster nodes run the guest
  - Evidence: README.md#Features
- Ordered teardown: deleting a fleet removes its VMs, DPF objects and Secrets.: Ordered teardown: deleting a fleet removes its VMs, DPF objects and Secrets.
  - Evidence: README.md#Features
- Progress at a glance: kubectl get simfleet shows admitted, provisioned and: Progress at a glance: kubectl get simfleet shows admitted, provisioned and
  - Evidence: README.md#Features

## Technology stack

- Languages: Go, Shell, Makefile, Ruby, Dockerfile, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: cel.dev/expr, dario.cat/mergo, github.com/Masterminds/goutils, github.com/Masterminds/semver/v3, github.com/Masterminds/sprig/v3, github.com/Mellanox/nic-configuration-operator, github.com/anchore/go-lzo, github.com/antlr4-go/antlr/v4, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/cenkalti/backoff/v5, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/diskfs/go-diskfs, github.com/djherbis/times, github.com/elliotwutingfeng/asciiset, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch/v5, github.com/felixge/httpsnoop, github.com/fluxcd/pkg/apis/meta, github.com/fluxcd/pkg/runtime, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/go-resty/resty/v2, github.com/go-task/slim-sprig/v3, github.com/google/cel-go, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/pprof, github.com/google/uuid, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/huandu/xstrings, github.com/inconshreveable/mousetrap, github.com/json-iterator/go, github.com/klauspost/compress, github.com/mitchellh/copystructure, github.com/mitchellh/reflectwalk, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/nvidia/doca-platform, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/opencontainers/go-digest, github.com/openshift/custom-resource-status, github.com/pierrec/lz4/v4, github.com/pkg/errors, github.com/pkg/xattr, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/shopspring/decimal, github.com/sirupsen/logrus, github.com/spf13/cast, github.com/spf13/cobra, github.com/spf13/pflag, github.com/spiffe/go-spiffe/v2, github.com/ulikunitz/xz, github.com/x448/float16, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/exporters/otlp/otlptrace, go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc, go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/trace, go.opentelemetry.io/proto/otlp, go.uber.org/multierr, go.uber.org/zap, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/exp, golang.org/x/mod, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/main.go, api/v1alpha1/groupversion_info.go, api/v1alpha1/mock_phase_delays.go, api/v1alpha1/mock_redfish_operations.go

## Setup and usage

- Quick start: This walks through the
- Quick start: zero-trust passthrough scenario,
- Quick start: which installs the DPF objects (BFB, DPUFlavor, DPUSet, service chain)
- Quick start: and a matching SimFleet.

## Limitations and caveats

- DOCA Platform Scale Sim: [](https://github.com/NVIDIA/doca-platform-scale-sim/actions/workflows/test.yml)
- DOCA Platform Scale Sim: [](https://github.com/NVIDIA/doca-platform-scale-sim/actions/workflows/e2e.yml)
- DOCA Platform Scale Sim: Simulate fleets of NVIDIA BlueField DPUs on Kubernetes, so the
- DOCA Platform Scale Sim: DOCA Platform Framework (DPF) can
- DOCA Platform Scale Sim: be tested at scale without the hardware.
- DOCA Platform Scale Sim: > This project is under active development. The v1alpha1 API may change
- DOCA Platform Scale Sim: > without notice, and only **zero-trust** DPF deployments are supported for
- DOCA Platform Scale Sim: > now. No container images or Helm charts are published yet: build them from

## Evidence and provenance

- README: https://github.com/NVIDIA/doca-platform-scale-sim/blob/main/README.md
- README SHA: 50a51ec0f7187063a749eaa49f3f19a798619dd9
- Manifests: Dockerfile, go.mod, Makefile, images/simfleet-node/Dockerfile, images/simfleet-node/Makefile
- Sampled source files: cmd/main.go, api/v1alpha1/groupversion_info.go, api/v1alpha1/mock_phase_delays.go, api/v1alpha1/mock_redfish_operations.go
- Git tree state: captured
- Evidence fingerprint: 8fd3cfa69c3b176f9a5ee794104e195749be1c2ecf0222593b40def51f254280

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
