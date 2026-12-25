# Azure/Kubernetes-Windows-GPU-Device-Plugin

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Kubernetes-Windows-GPU-Device-Plugin
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:22:37+00:00

## Project purpose

This repository contains Kubernetes device plugins for exposing GPUs to Windows containers. The plugins include the following features:

## Why this project is used

The Kubernetes Device Plugins for Windows GPUs

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Go, PowerShell, Python, CMake, C, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/fsnotify/fsnotify, github.com/gogo/protobuf, github.com/golang/protobuf, github.com/hashicorp/hcl, github.com/magiconair/properties, github.com/mitchellh/mapstructure, github.com/pelletier/go-toml, github.com/pelletier/go-toml/v2, github.com/spf13/afero, github.com/spf13/cast, github.com/spf13/jwalterweatherman, github.com/spf13/pflag, github.com/spf13/viper, github.com/subosito/gotenv, go.uber.org/atomic, go.uber.org/multierr, go.uber.org/zap, golang.org/x/exp, golang.org/x/net, golang.org/x/sys, golang.org/x/text, google.golang.org/genproto, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/ini.v1, gopkg.in/yaml.v2, gopkg.in/yaml.v3, k8s.io/kubelet
- Build/package tools: CMake configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: plugins/cmd/device-plugin-mcdm/main.go, plugins/cmd/device-plugin-wddm/main.go, plugins/cmd/gen-device-mounts/main.go, plugins/cmd/query-hcs-capabilities/main.go

## Setup and usage

- Installation: Once one or more compatible worker nodes have been added to a Kubernetes cluster then the device plugins can be installed. The recommended method of installing the Kubernetes device plugins is to use the provided deployment YAML, which deploys each plugin as a Kubernetes DaemonSet that runs on every Windows Server 2022 worker node as a HostProcess 
- Installation: kubectl apply -f "https://raw.githubusercontent.com/TensorWorks/directx-device-plugins/main/deployments/default-daemonsets.yml"
- Installation: Configuration options can be passed to the device plugins by either setting environment variable values directly on the Pod spec or by creating and consuming a ConfigMap. Examples of both of these mechanisms are provided:
- Installation: - multitenancy-inline.yml
- Installation: - multitenancy-configmap.yml
- Testing the installation: A number of example workloads are provided in the examples directory to test that the device plugins are allocating and mounting DirectX devices correctly. These examples include basic tests to verify device detection, simple workloads to test that DirectX APIs function correctly, and vendor-specific workloads that test non-DirectX APIs.
- Testing the installation: The following examples should work when running on all DirectX devices:
- Testing the installation: - **device-discovery**: runs a test program that uses the device discovery library enumerate DirectX devices and print their details. This is useful for verifying that a container can see the GPUs that were allocated to it. Versions of this example are available for requesting compute-only devices and display devices.

## Limitations and caveats

- Known limitations: TensorWorks is aware of the following limitations that currently apply when using the Kubernetes device plugins for DirectX:
- Known limitations: - When running the device plugins on Kubernetes worker nodes with multiple DirectX devices, containers will sometimes see all host devices even when only a single device is mounted. We believe this is a bug in the underlying Host Compute Service (HCS) in Windows Server 2022 and investigation is ongoing. In the meantime, we recommend deploying the d
- Known limitations: - The current version of the NVIDIA GPU driver does not appear to support Vulkan inside Windows containers. This is a limitation of the device driver itself, not the Kubernetes device plugins.

## Evidence and provenance

- README: https://github.com/Azure/Kubernetes-Windows-GPU-Device-Plugin/blob/main/README.md
- README SHA: 8ca735a30f733eaaa3715f8de5c5d70c5ddeb1e8
- Manifests: library/CMakeLists.txt, plugins/go.mod
- Sampled source files: plugins/cmd/device-plugin-mcdm/main.go, plugins/cmd/device-plugin-wddm/main.go, plugins/cmd/gen-device-mounts/main.go, plugins/cmd/query-hcs-capabilities/main.go
- Git tree state: captured
- Evidence fingerprint: 5112fb1c82acb71a2a57b9debd0c772b61a1512bc38b64bae5282e6736f8da13

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
