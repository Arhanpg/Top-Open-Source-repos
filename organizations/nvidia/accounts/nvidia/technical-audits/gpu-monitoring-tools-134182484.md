# NVIDIA/gpu-monitoring-tools

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/gpu-monitoring-tools
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T09:00:36+00:00

## Project purpose

This repository has been deprecated with the underlying components moved to their own repositories as noted below. The repository has also been archived; setting it to readonly.

## Why this project is used

Tools for monitoring NVIDIA GPUs on Linux

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, Go, Shell, Makefile, Mustache, Dockerfile, HCL
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Masterminds/semver, github.com/NVIDIA/gpu-monitoring-tools/bindings/go/dcgm, github.com/gorilla/mux, github.com/sirupsen/logrus, github.com/stretchr/testify, github.com/urfave/cli/v2, google.golang.org/grpc, k8s.io/kubelet, k8s.io/kubernetes
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: pkg/main.go, bindings/go/samples/dcgm/deviceInfo/main.go, bindings/go/samples/dcgm/dmon/main.go, bindings/go/samples/dcgm/health/main.go

## Setup and usage

- Quickstart: To gather metrics on a GPU node, simply start the dcgm-exporter container:
- Quickstart: $ docker run -d --gpus all --rm -p 9400:9400 nvcr.io/nvidia/k8s/dcgm-exporter:2.0.13-2.1.2-ubuntu18.04
- Quickstart: $ curl localhost:9400/metrics
- Quickstart on Kubernetes: Note: Consider using the NVIDIA GPU Operator rather than DCGM-Exporter directly.
- Quickstart on Kubernetes: Ensure you have already setup your cluster with the default runtime as NVIDIA.
- Quickstart on Kubernetes: The recommended way to install DCGM-Exporter is to use the Helm chart:
- Quickstart on Kubernetes: $ helm repo add gpu-helm-charts \
- Quickstart on Kubernetes: https://nvidia.github.io/gpu-monitoring-tools/helm-charts

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/gpu-monitoring-tools/blob/master/README.md
- README SHA: 5cdd9be6db80d833d0d7c7d2e36bef89d47b7506
- Manifests: go.mod, Makefile, pkg/Dockerfile, pkg/go.mod, bindings/go/dcgm/go.mod, vendor/github.com/gorilla/mux/go.mod
- Sampled source files: pkg/main.go, bindings/go/samples/dcgm/deviceInfo/main.go, bindings/go/samples/dcgm/dmon/main.go, bindings/go/samples/dcgm/health/main.go
- Git tree state: captured
- Evidence fingerprint: ae74f52728aa8e051c7fa2ed98a88d93ea273139dfb467767b94bd0e04c6db36

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
