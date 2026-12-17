# kyma-project/rt-bootstrapper

- Company: SAP
- Account: kyma-project
- Repository: https://github.com/kyma-project/rt-bootstrapper
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T01:49:50+00:00

## Project purpose

This repository contains the source code for the Runtime Bootstrapper (rt-bootstrapper) Kyma component used to configure Kyma runtime components running in markets with individual infrastructure setups.

## Why this project is used

This repository contains the source code for the Runtime Bootstrapper (rt-bootstrapper) Kyma component used to configure Kyma runtime components running in markets with individual infrastructure setups.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Masterminds/semver/v3, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch/v5, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/gabriel-vasile/mimetype, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-openapi/core/json, github.com/go-openapi/go-yaml, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/go-playground/locales, github.com/go-playground/universal-translator, github.com/go-playground/validator/v10, github.com/go-task/slim-sprig/v3, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/pprof, github.com/google/uuid, github.com/json-iterator/go, github.com/leodido/go-urn, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/spf13/pflag, github.com/stretchr/testify, github.com/x448/float16, go.uber.org/multierr, go.uber.org/zap, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/mod, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, golang.org/x/tools, gomodules.xyz/jsonpatch/v2, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0, k8s.io/api, k8s.io/apiextensions-apiserver, k8s.io/apimachinery, k8s.io/client-go, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/utils, sigs.k8s.io/controller-runtime, sigs.k8s.io/json, sigs.k8s.io/randfill, sigs.k8s.io/structured-merge-diff/v6, sigs.k8s.io/yaml
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/main.go, internal/webhook/server/server.go, internal/webhook/server/suite_test.go, pkg/api/v1/ctb_values.go

## Setup and usage

- Installation with Kyma Control Plane: In environments with individual infrastructure setups, Runtime Bootstrapper is installed and configured automatically by Kyma Control Plane (KCP) in all provisioned Kyma runtimes.
- Installation with kubectl: To enable Runtime Bootstrapper in your Kyma cluster, apply the release manifest using kubectl:
- Installation with kubectl: kubectl apply -f https://github.com/kyma-project/rt-bootstrapper/releases/latest/download/rt-bootstrapper.yaml
- Installation in the k3d Cluster Using Make Targets: 1. Clone the project.
- Installation in the k3d Cluster Using Make Targets: git clone https://github.com/kyma-project/rt-boostrapper.git && cd rt-boostrapper/
- Installation in the k3d Cluster Using Make Targets: 2. Create a new k3d cluster and run Runtime Bootstrapper from the main branch.
- Installation in the k3d Cluster Using Make Targets: k3d cluster create test-cluster
- Usage: To use Runtime Bootstrapper, label your Kubernetes namespaces and Pods accordingly.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/kyma-project/rt-bootstrapper/blob/main/README.md
- README SHA: 663cf4e87007d16f1d0a2924e26122d782ddfaa9
- Manifests: Dockerfile, go.mod, Makefile
- Sampled source files: cmd/main.go, internal/webhook/server/server.go, internal/webhook/server/suite_test.go, pkg/api/v1/ctb_values.go
- Git tree state: captured
- Evidence fingerprint: 8c18131cf63ef6b092a4cd3ed2c7a1a3163c81f1b0d866b4216914350e9f1840

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
