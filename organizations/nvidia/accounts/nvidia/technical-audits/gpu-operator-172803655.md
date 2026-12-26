# NVIDIA/gpu-operator

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/gpu-operator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T09:01:48+00:00

## Project purpose

Kubernetes provides access to special hardware resources such as NVIDIA GPUs, NICs, Infiniband adapters and other devices through the device plugin framework. However, configuring and managing nodes with these hardware resources requires configuration of multiple software components such as drivers, container runtimes or other libraries which are difficult and prone to errors. The NVIDIA GPU Operator uses the operator framework within Kubernetes to automate the management of all NVIDIA software components needed to provision GPU. These components include the NVIDIA drivers (to enable CUDA), Kubernetes device plugin for GPUs, the NVIDIA Container Runtime, automatic node labelling, DCGM based monitoring and others.

## Why this project is used

NVIDIA GPU Operator creates, configures, and manages GPUs in Kubernetes

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile, Dockerfile, Mustache, HCL
- Frameworks/libraries: Unknown / not established
- Dependency names: cyphar.com/go-pathrs, dario.cat/mergo, github.com/Azure/go-ansiterm, github.com/MakeNowJust/heredoc, github.com/Masterminds/goutils, github.com/Masterminds/semver/v3, github.com/Masterminds/sprig/v3, github.com/Mellanox/maintenance-operator/api, github.com/NVIDIA/go-nvlib, github.com/NVIDIA/go-nvml, github.com/NVIDIA/k8s-kata-manager, github.com/NVIDIA/k8s-operator-libs, github.com/NVIDIA/nvidia-container-toolkit, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/cespare/xxhash/v2, github.com/chai2010/gettext-go, github.com/cyphar/filepath-securejoin, github.com/davecgh/go-spew, github.com/docker/libtrust, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/exponent-io/jsonpath, github.com/fatih/camelcase, github.com/fatih/color, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-errors/errors, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/go-task/slim-sprig/v3, github.com/gobuffalo/flect, github.com/golang/groupcache, github.com/google/btree, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/go-licenses/v2, github.com/google/licenseclassifier/v2, github.com/google/pprof, github.com/google/uuid, github.com/gorilla/websocket, github.com/huandu/xstrings, github.com/inconshreveable/mousetrap, github.com/jandelgado/gcov2lcov, github.com/json-iterator/go, github.com/klauspost/compress, github.com/liggitt/tabwriter, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mitchellh/copystructure, github.com/mitchellh/go-wordwrap, github.com/mitchellh/reflectwalk, github.com/moby/spdystream, github.com/moby/sys/devices, github.com/moby/term, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/monochromegane/go-gitignore, github.com/munnerz/goautoneg, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/opencontainers/cgroups, github.com/opencontainers/go-digest, github.com/openshift/api, github.com/openshift/client-go, github.com/operator-framework/api, github.com/otiai10/copy, github.com/peterbourgon/diskv, github.com/pmezard/go-difflib, github.com/prometheus-operator/prometheus-operator/pkg/apis/monitoring, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/regclient/regclient, github.com/russross/blackfriday/v2, github.com/sergi/go-diff, github.com/shopspring/decimal, github.com/sirupsen/logrus, github.com/spf13/cast, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stretchr/testify, github.com/ulikunitz/xz, github.com/urfave/cli/v3, github.com/x448/float16, github.com/xlab/treeprint, go.opencensus.io, go.uber.org/multierr, go.uber.org/zap, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/mod, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/telemetry, golang.org/x/text, golang.org/x/tools, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/cleanup-gpuclusters/main.go, cmd/gpu-config-manager/main.go, cmd/gpu-operator-certification/main.go, cmd/gpu-operator/main.go

## Setup and usage

- Quick Start: This section provides a quick guide for deploying the GPU Operator with the data center driver.
- Quick Start: Make sure your Kubernetes cluster meets the prerequisites and is listed on the platform support page.
- Quick Start: **Step 1: Add the NVIDIA Helm repository**
- Quick Start: helm repo add nvidia https://helm.ngc.nvidia.com/nvidia \
- Quick Start: **Step 2: Deploy GPU Operator**
- Quick Start: helm install --wait --generate-name \
- Quick Start: -n gpu-operator --create-namespace \
- Quick Start: After installation, the GPU Operator and its operands should be up and running.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/gpu-operator/blob/main/README.md
- README SHA: f22fda2fad83cda632b31c140e3d22cb784781bc
- Manifests: go.mod, Makefile, docker/Dockerfile, tools/go.mod, tests/e2e/Makefile, vendor/go.uber.org/multierr/Makefile
- Sampled source files: cmd/cleanup-gpuclusters/main.go, cmd/gpu-config-manager/main.go, cmd/gpu-operator-certification/main.go, cmd/gpu-operator/main.go
- Git tree state: captured
- Evidence fingerprint: f3c734439b716afce2f2f74e16cfc78c497f4035485ff657f2a3bf0537592dc9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
