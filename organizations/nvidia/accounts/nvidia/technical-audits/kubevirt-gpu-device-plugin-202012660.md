# NVIDIA/kubevirt-gpu-device-plugin

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/kubevirt-gpu-device-plugin
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:06:49+00:00

## Project purpose

> Starting from v1.1.0, we will only be supporting KubeVirt v0.36.0 or newer. Please use v1.0.1 for compatibility with older KubeVirt versions.

## Why this project is used

NVIDIA k8s device plugin for Kubevirt

## Core features

- Discovers Nvidia GPUs which are bound to VFIO-PCI driver and exposes them as devices available to be attached to VM in passthrough mode.: Discovers Nvidia GPUs which are bound to VFIO-PCI driver and exposes them as devices available to be attached to VM in passthrough mode.
  - Evidence: README.md#Features
- Discovers Nvidia vGPUs configured on a kubernetes node and exposes them to be attached to KubeVirt VMs: Discovers Nvidia vGPUs configured on a kubernetes node and exposes them to be attached to KubeVirt VMs
  - Evidence: README.md#Features
- Performs basic health checks on the GPU on a kubernetes node.: Performs basic health checks on the GPU on a kubernetes node.
  - Evidence: README.md#Features

## Technology stack

- Languages: Go, Shell, Makefile, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Masterminds/semver/v3, github.com/NVIDIA/gpu-monitoring-tools, github.com/davecgh/go-spew, github.com/fsnotify/fsnotify, github.com/go-logr/logr, github.com/go-task/slim-sprig/v3, github.com/golang/groupcache, github.com/google/go-cmp, github.com/google/licenseclassifier/v2, github.com/google/pprof, github.com/inconshreveable/mousetrap, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/otiai10/copy, github.com/rogpeppe/go-internal, github.com/sergi/go-diff, github.com/spf13/cobra, github.com/spf13/pflag, go.opencensus.io, go.yaml.in/yaml/v3, golang.org/x/mod, golang.org/x/net, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/tools, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/check.v1, k8s.io/klog/v2, k8s.io/kubelet
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/main.go, pkg/device_plugin/device_plugin.go, pkg/device_plugin/device_plugin_suite_test.go, pkg/device_plugin/device_plugin_test.go

## Setup and usage

- Quick Start: Before starting the device plug, the GPUs on a kubernetes node need to be configured to be in GPU passthrough mode or vGPU mode

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/kubevirt-gpu-device-plugin/blob/master/README.md
- README SHA: 68c68d58e86aa0626592757ae7ee78654598ae95
- Manifests: go.mod, Makefile, tools/go.mod, deployments/container/Makefile, vendor/google.golang.org/grpc/Makefile, vendor/github.com/Masterminds/semver/v3/Makefile
- Sampled source files: cmd/main.go, pkg/device_plugin/device_plugin.go, pkg/device_plugin/device_plugin_suite_test.go, pkg/device_plugin/device_plugin_test.go
- Git tree state: captured
- Evidence fingerprint: 855478e81e0c3f5f01c9f9e29dda3d0ff24418e23a7ba6eb29a161f29828737a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
