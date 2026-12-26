# NVIDIA/gpu-feature-discovery

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/gpu-feature-discovery
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T08:59:24+00:00

## Project purpose

With the v0.15.0 release of the NVIDIA GPU Device Plugin and GPU Feature Discovery, the migration of development for GPU Feature Discovery to the https://github.com/NVIDIA/k8s-device-plugin is complete.

## Why this project is used

GPU plugin to the node feature discovery for Kubernetes

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Python, Mustache, Shell, HCL
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/NVIDIA/go-gpuallocator, github.com/NVIDIA/go-nvml, github.com/NVIDIA/gpu-monitoring-tools, github.com/NVIDIA/k8s-device-plugin, github.com/container-orchestrated-devices/container-device-interface, github.com/cpuguy83/go-md2man/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/fsnotify/fsnotify, github.com/go-logr/logr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/gogo/protobuf, github.com/golang/protobuf, github.com/google/gnostic, github.com/google/go-cmp, github.com/google/gofuzz, github.com/google/uuid, github.com/josharian/intern, github.com/json-iterator/go, github.com/mailru/easyjson, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/opencontainers/runc, github.com/opencontainers/runtime-spec, github.com/opencontainers/runtime-tools, github.com/pmezard/go-difflib, github.com/russross/blackfriday/v2, github.com/stretchr/testify, github.com/syndtr/gocapability, github.com/urfave/cli/v2, github.com/xrash/smetrics, gitlab.com/nvidia/cloud-native/go-nvlib, golang.org/x/mod, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, google.golang.org/appengine, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/inf.v0, gopkg.in/yaml.v2, gopkg.in/yaml.v3, k8s.io/api, k8s.io/apimachinery, k8s.io/client-go, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/kubernetes, k8s.io/utils, sigs.k8s.io/json, sigs.k8s.io/node-feature-discovery, sigs.k8s.io/structured-merge-diff/v4, sigs.k8s.io/yaml
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/gpu-feature-discovery/main.go, cmd/gpu-feature-discovery/main_test.go, cmd/gpu-feature-discovery/mig_test.go, cmd/gpu-feature-discovery/watchers.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/gpu-feature-discovery/blob/main/README.md
- README SHA: 8e643c78848e8058e154d5c9212efc0be18a0388
- Manifests: go.mod, Makefile, deployments/container/Makefile, vendor/sigs.k8s.io/json/Makefile, vendor/github.com/munnerz/goautoneg/Makefile, vendor/github.com/emicklei/go-restful/v3/Makefile
- Sampled source files: cmd/gpu-feature-discovery/main.go, cmd/gpu-feature-discovery/main_test.go, cmd/gpu-feature-discovery/mig_test.go, cmd/gpu-feature-discovery/watchers.go
- Git tree state: captured
- Evidence fingerprint: eb134c758b7d501bdea5bb4a78474f4728ab392dc360a4ad01796278a70231cb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
