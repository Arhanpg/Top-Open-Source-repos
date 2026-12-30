# NVIDIA/k8s-test-infra

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/k8s-test-infra
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:45:32+00:00

## Project purpose

---

## Why this project is used

:coffee:️ Simulate NVIDIA GPU infrastructure on CPU nodes in Kubernetes

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, C, Shell, Makefile, Go Template, Dockerfile, Python, Starlark
- Frameworks/libraries: Unknown / not established
- Dependency names: cel.dev/expr, github.com/Masterminds/semver/v3, github.com/NVIDIA/go-nvml, github.com/antlr4-go/antlr/v4, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/cespare/xxhash/v2, github.com/containerd/log, github.com/containerd/nri, github.com/containerd/ttrpc, github.com/cyphar/filepath-securejoin, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-chi/chi/v5, github.com/go-logr/logr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/go-task/slim-sprig/v3, github.com/google/cel-go, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/pprof, github.com/google/uuid, github.com/inconshreveable/mousetrap, github.com/json-iterator/go, github.com/klauspost/compress, github.com/knqyf263/go-plugin, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/opencontainers/runtime-spec, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/sirupsen/logrus, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stretchr/testify, github.com/tetratelabs/wazero, github.com/ulikunitz/xz, github.com/urfave/cli/v3, github.com/vishvananda/netlink, github.com/vishvananda/netns, github.com/x448/float16, go.opentelemetry.io/otel, go.opentelemetry.io/otel/trace, go.uber.org/multierr, go.uber.org/zap, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/exp, golang.org/x/mod, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, golang.org/x/tools, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0, k8s.io/api, k8s.io/apiextensions-apiserver, k8s.io/apimachinery, k8s.io/apiserver, k8s.io/client-go, k8s.io/component-base, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/kubelet, k8s.io/utils, sigs.k8s.io/json, sigs.k8s.io/node-feature-discovery, sigs.k8s.io/node-feature-discovery/api/nfd, sigs.k8s.io/randfill, sigs.k8s.io/structured-merge-diff/v6, sigs.k8s.io/yaml
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .github/actions/repo-automation/src/index.js, cmd/check-fabric/main.go, cmd/control-plane/main.go, cmd/generate-bridge/main.go

## Setup and usage

- Quick start: kind create cluster --name mokka
- Quick start: helm install nvml-mock oci://ghcr.io/nvidia/k8s-test-infra/chart/nvml-mock \
- Quick start: --namespace mokka --create-namespace
- Quick start: Every node now reports four mock GB300 GPUs. Swap in a100, b200, gb200,
- Quick start: h100, l40s, t4 or vrnvl72 with --set gpu.profile= .
- Quick start: Simulation depth by area
- Quick start: breaks this down per surface — GPU and NVML, Kubernetes allocation, metrics, PCI
- Quick start: and NUMA, NVLink, NVSwitch and Fabric Manager, and InfiniBand — with what each

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/k8s-test-infra/blob/main/README.md
- README SHA: ca6bbd154833028c6b7926f88df98910538eaf23
- Manifests: go.mod, Makefile, deployments/control-plane/Dockerfile, deployments/devel/Dockerfile, deployments/imex-binaries/Dockerfile, deployments/mokka-kwok/Dockerfile
- Sampled source files: .github/actions/repo-automation/src/index.js, cmd/check-fabric/main.go, cmd/control-plane/main.go, cmd/generate-bridge/main.go
- Git tree state: captured
- Evidence fingerprint: 3ad2372075febfbd18582842c71f395c4c820a9f0fcb5a1af21ed905919d8591

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
