# GoogleCloudPlatform/container-engine-accelerators

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/container-engine-accelerators
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:29:56+00:00

## Project purpose

This repository is a collection of installation recipes and integration utilities for consuming Hardware Accelerators in Google Kubernetes Engine.

## Why this project is used

Collection of tools and examples for managing Accelerated workloads in Kubernetes Engine

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Python, Shell, Dockerfile, Makefile, C
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go/compute/metadata, github.com/NVIDIA/go-nvml, github.com/NVIDIA/gpu-monitoring-tools, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/containerd/nri, github.com/containerd/ttrpc, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch, github.com/fsnotify/fsnotify, github.com/go-logr/logr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/gogo/protobuf, github.com/golang/glog, github.com/golang/groupcache, github.com/golang/protobuf, github.com/google/gnostic, github.com/google/go-cmp, github.com/google/gofuzz, github.com/google/uuid, github.com/josharian/intern, github.com/json-iterator/go, github.com/mailru/easyjson, github.com/matttproud/golang_protobuf_extensions, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/opencontainers/runtime-spec, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/sirupsen/logrus, github.com/stretchr/testify, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/inf.v0, gopkg.in/yaml.v2, gopkg.in/yaml.v3, k8s.io/api, k8s.io/apimachinery, k8s.io/client-go, k8s.io/cri-api, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/kubelet, k8s.io/utils, sigs.k8s.io/json, sigs.k8s.io/structured-merge-diff/v4, sigs.k8s.io/yaml
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/gpu_bug_report/main.go, cmd/gpu_bug_report/deps_test.go, cmd/gpu_bug_report/events.go, cmd/gpu_bug_report/events_test.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/container-engine-accelerators/blob/master/README.md
- README SHA: b1e095c2e499dcd495bf059858d6bc11a36da034
- Manifests: Dockerfile, go.mod, Makefile, nri_device_injector/Dockerfile, nvidia-persistenced-installer/Dockerfile, partition_gpu/Dockerfile
- Sampled source files: cmd/gpu_bug_report/main.go, cmd/gpu_bug_report/deps_test.go, cmd/gpu_bug_report/events.go, cmd/gpu_bug_report/events_test.go
- Git tree state: captured
- Evidence fingerprint: a7270e9bec3e937b2087d37ad6972d881a28b090b415c14224e68ffd4cd22bfd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
