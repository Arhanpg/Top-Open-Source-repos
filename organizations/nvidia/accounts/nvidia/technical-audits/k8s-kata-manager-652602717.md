# NVIDIA/k8s-kata-manager

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/k8s-kata-manager
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T23:51:17+00:00

## Project purpose

The k8s-kata-manager project provides tools for configuring Kata runtime classes with OCI container runtimes on Kubernetes.

## Why this project is used

The k8s-kata-manager project provides tools for configuring Kata runtime classes with OCI container runtimes on Kubernetes.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/BurntSushi/toml, github.com/NVIDIA/go-nvlib, github.com/NVIDIA/go-nvml, github.com/NVIDIA/nvidia-container-toolkit, github.com/cpuguy83/go-md2man/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/gogo/protobuf, github.com/google/gnostic-models, github.com/google/uuid, github.com/josharian/intern, github.com/json-iterator/go, github.com/mailru/easyjson, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/opencontainers/runtime-spec, github.com/opencontainers/runtime-tools, github.com/pelletier/go-toml, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/russross/blackfriday/v2, github.com/sirupsen/logrus, github.com/stretchr/testify, github.com/syndtr/gocapability, github.com/urfave/cli/v2, github.com/x448/float16, github.com/xrash/smetrics, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/mod, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0, gopkg.in/yaml.v3, k8s.io/api, k8s.io/apimachinery, k8s.io/client-go, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/utils, oras.land/oras-go/v2, sigs.k8s.io/json, sigs.k8s.io/randfill, sigs.k8s.io/structured-merge-diff/v6, sigs.k8s.io/yaml, tags.cncf.io/container-device-interface, tags.cncf.io/container-device-interface/specs-go
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/k8s-kata-manager/main.go, cmd/kata-manager/main.go, cmd/kata-manager/containerd/containerd.go, cmd/kata-manager/pull/pull.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/k8s-kata-manager/blob/main/README.md
- README SHA: 2b082389512f92624d09658e588d6213f7d604d5
- Manifests: go.mod, Makefile, deployments/container/Dockerfile, deployments/container/Makefile, deployments/devel/Dockerfile, vendor/sigs.k8s.io/json/Makefile
- Sampled source files: cmd/k8s-kata-manager/main.go, cmd/kata-manager/main.go, cmd/kata-manager/containerd/containerd.go, cmd/kata-manager/pull/pull.go
- Git tree state: captured
- Evidence fingerprint: 02be764a0fb166b2fcf35b5bdbe6478ed065e1c1b343d472c0ebaf671f9a39fc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
