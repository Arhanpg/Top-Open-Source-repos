# google/cc-device-plugin

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/cc-device-plugin
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:23:51+00:00

## Project purpose

This is a [Kubernetes][k8s] [device plugin][dp] implementation that enables the registration of Confidential Computing devices in a Google Kubernetes Engine (GKE) cluster for compute workloads. With the appropriate [GKE setup][gke-cc-docs] and this plugin deployed, your Kubernetes cluster will be able to run jobs (e.g., Attestation) that require Confidential Computing devices.

## Why this project is used

A Kubernetes device plugin that exposes Confidential Computing devices to workloads in Google Kubernetes Engine (GKE) clusters.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/go-kit/log, github.com/go-logfmt/logfmt, github.com/go-logr/logr, github.com/gogo/protobuf, github.com/golang/protobuf, github.com/matttproud/golang_protobuf_extensions, github.com/oklog/run, github.com/pkg/errors, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/spf13/pflag, golang.org/x/net, golang.org/x/sys, golang.org/x/text, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, k8s.io/klog/v2, k8s.io/kubelet
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, deviceplugin/ccdevice.go, deviceplugin/ccdevice_test.go, deviceplugin/plugin.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: This plugin targets Kubernetes v1.18+ for AMD SEV. For other Confidential
- Limitations: Computing technologies, the minimum required GKE versions (when using Ubuntu
- Limitations: node images) are branch-dependent:
- Limitations: * **AMD SEV-SNP:** v1.33.5-gke.1350000+ or v1.34.1-gke.2037000+
- Limitations: * **Intel TDX:** v1.33.5-gke.1697000+ or v1.34.1-gke.2909000+
- Limitations: * Refer to [Confidential VM Supported Configurations][supported-configs]
- Limitations: for specific version and region availability.

## Evidence and provenance

- README: https://github.com/google/cc-device-plugin/blob/main/README.md
- README SHA: c1d517c405f11e8745d1dce4df2085a61f804aeb
- Manifests: Dockerfile, go.mod
- Sampled source files: main.go, deviceplugin/ccdevice.go, deviceplugin/ccdevice_test.go, deviceplugin/plugin.go
- Git tree state: captured
- Evidence fingerprint: f4549206280d94b80c6349bfdbc4422e5f0c182136247b8f2cd88880bd37084f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
