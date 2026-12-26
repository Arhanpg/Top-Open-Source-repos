# NVIDIA/harbor-reef-operator

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/harbor-reef-operator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T09:15:00+00:00

## Project purpose

Kubernetes operator for the Harbor Reef image caching system. It provides two controllers:

## Why this project is used

Kubernetes Operator for Harbor Reef Image Cache

## Core features

- Watches Pods using controller-runtime informers: Watches Pods using controller-runtime informers
  - Evidence: README.md#Features
- Controller caches pod status and uses event handling to watch pod events: Controller caches pod status and uses event handling to watch pod events
  - Evidence: README.md#Features
- **Selective patching**: Only patches containers that are actually in ImagePullBackOff/ErrImagePull state, preventing unnecessary restarts of healthy containers: **Selective patching**: Only patches containers that are actually in ImagePullBackOff/ErrImagePull state, preventing unnecessary restarts of healthy containers
  - Evidence: README.md#Features
- **Incremental patching**: Can re-process pods when new containers enter ImagePullBackOff (e.g., main containers after init containers complete): **Incremental patching**: Can re-process pods when new containers enter ImagePullBackOff (e.g., main containers after init containers complete)
  - Evidence: README.md#Features
- **Per-container idempotency**: Tracks which containers have been patched in harbor-reef/patched-containers annotation to ensure each container is only patched o: **Per-container idempotency**: Tracks which containers have been patched in harbor-reef/patched-containers annotation to ensure each container is only patched once (prevents loops)
  - Evidence: README.md#Features
- Adds audit annotation harbor-reef/patched with timestamp for logging purposes: Adds audit annotation harbor-reef/patched with timestamp for logging purposes
  - Evidence: README.md#Features

## Technology stack

- Languages: Go, Makefile, Go Template, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch/v5, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonname, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/gogo/protobuf, github.com/google/btree, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/uuid, github.com/json-iterator/go, github.com/kylelemons/godebug, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/spf13/pflag, github.com/x448/float16, go.uber.org/multierr, go.uber.org/zap, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, golang.org/x/tools, gomodules.xyz/jsonpatch/v2, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0, k8s.io/api, k8s.io/apiextensions-apiserver, k8s.io/apimachinery, k8s.io/client-go, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/utils, sigs.k8s.io/controller-runtime, sigs.k8s.io/json, sigs.k8s.io/randfill, sigs.k8s.io/structured-merge-diff/v6, sigs.k8s.io/yaml
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, pkg/apis/v1alpha1/groupversion_info.go, pkg/apis/v1alpha1/types.go, pkg/apis/v1alpha1/zz_generated.deepcopy.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: - Vulnerability disclosure: SECURITY.md
- Security: - Do not file public issues for security reports.

## Evidence and provenance

- README: https://github.com/NVIDIA/harbor-reef-operator/blob/main/README.md
- README SHA: 1d5d7e7b77b4a69c5969c0ca22265d9130583377
- Manifests: Dockerfile, go.mod, Makefile
- Sampled source files: main.go, pkg/apis/v1alpha1/groupversion_info.go, pkg/apis/v1alpha1/types.go, pkg/apis/v1alpha1/zz_generated.deepcopy.go
- Git tree state: captured
- Evidence fingerprint: c54b75d732b7d56be851527715308a17f602f19f0f90dacdb011ccfffc1083f0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
