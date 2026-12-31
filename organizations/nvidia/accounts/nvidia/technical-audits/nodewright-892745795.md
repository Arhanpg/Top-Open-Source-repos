# NVIDIA/nodewright

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/nodewright
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:13:57+00:00

## Project purpose

**NodeWright** is a Kubernetes-aware package manager for cluster administrators to safely modify and maintain underlying host declaratively at scale.

## Why this project is used

A Kubernetes Operator to manage Node OS customizations.

## Core features

- **Interruption Budget:** percent of nodes or count: **Interruption Budget:** percent of nodes or count
  - Evidence: README.md#Key Features
- **Node Selectors:** selectors for which nodes to apply to (node labels): **Node Selectors:** selectors for which nodes to apply to (node labels)
  - Evidence: README.md#Key Features
- **Pod Non Interrupt Labels:** labels for pods to **never** interrupt: **Pod Non Interrupt Labels:** labels for pods to **never** interrupt
  - Evidence: README.md#Key Features
- **Package Interrupt:** service (containerd, cron, anything systemd), or reboot: **Package Interrupt:** service (containerd, cron, anything systemd), or reboot
  - Evidence: README.md#Key Features
- **Additional Tolerations:** are tolerations added to the packages: **Additional Tolerations:** are tolerations added to the packages
  - Evidence: README.md#Key Features
- **Runtime Required**: requires node to come into the cluster with a taint, and will do work prior to removing custom taint.: **Runtime Required**: requires node to come into the cluster with a taint, and will do work prior to removing custom taint.
  - Evidence: README.md#Key Features
- **Resource Management:** NodeWright uses Kubernetes LimitRange to set default CPU and memory requests/limits for all containers in its namespace. You can overri: **Resource Management:** NodeWright uses Kubernetes LimitRange to set default CPU and memory requests/limits for all containers in its namespace. You can override these defaults per-package in your NodeWright CR. Strict validation is enforced: if you set any resource override, you must set all four fields (cpuRequest, cpuLimit, memoryRequest, memoryLimit), and limits must be >= requests. See docs/operations/resource-management.md for details and examples.
  - Evidence: README.md#Key Features
- **Explicit Uninstall**: controlled, explicit uninstall of packages from nodes with uninstall.enabled and uninstall.apply fields, webhook guards, finalizer-drive: **Explicit Uninstall**: controlled, explicit uninstall of packages from nodes with uninstall.enabled and uninstall.apply fields, webhook guards, finalizer-driven cleanup on CR deletion, and cancel support.
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Go, Shell, JavaScript, Makefile, Python, Go Template, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cel.dev/expr, github.com/Azure/go-ansiterm, github.com/Masterminds/semver/v3, github.com/antlr4-go/antlr/v4, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/cenkalti/backoff/v7, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/felixge/httpsnoop, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-errors/errors, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-logr/zapr, github.com/go-openapi/core/json, github.com/go-openapi/go-yaml, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/go-task/slim-sprig/v3, github.com/google/btree, github.com/google/cel-go, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/pprof, github.com/google/uuid, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/inconshreveable/mousetrap, github.com/json-iterator/go, github.com/liggitt/tabwriter, github.com/moby/term, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/monochromegane/go-gitignore, github.com/munnerz/goautoneg, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/pandatix/go-abnf, github.com/peterbourgon/diskv, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/santhosh-tekuri/jsonschema/v6, github.com/sethvargo/go-envconfig/v2, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stretchr/objx, github.com/stretchr/testify, github.com/x448/float16, github.com/xlab/treeprint, github.com/yuin/gopher-lua, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/exporters/otlp/otlptrace, go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/trace, go.opentelemetry.io/proto/otlp, go.uber.org/multierr, go.uber.org/zap, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/exp, golang.org/x/mod, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, golang.org/x/tools, gomodules.xyz/jsonpatch/v2, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0, k8s.io/api
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: agent/cmd/agent/main.go, operator/cmd/cli/main.go, operator/cmd/manager/main.go, tools/cmd/agentrules/main.go

## Setup and usage

- Verify installation: kubectl nodewright version --client-only
- Verify installation: See the full CLI documentation for a specific version, oras, the release archives, building from source, and detailed usage and examples.

## Limitations and caveats

- Security: Please report security vulnerabilities through NVIDIA's Security Vulnerability Form. Do **not** file public GitHub issues for security reports. See SECURITY.md for details.

## Evidence and provenance

- README: https://github.com/NVIDIA/nodewright/blob/main/README.md
- README SHA: ee7d17e0b553f1ab1e4ef7749a9754ea85c021f5
- Manifests: Makefile, agent/go.mod, agent/Makefile, operator/go.mod, operator/Makefile, tools/go.mod
- Sampled source files: agent/cmd/agent/main.go, operator/cmd/cli/main.go, operator/cmd/manager/main.go, tools/cmd/agentrules/main.go
- Git tree state: captured
- Evidence fingerprint: 32e1c9063a92b7a2a0570745760ed612b9086a9daeb10886f8823bad37130e22

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
