# awslabs/aws-virtual-gpu-device-plugin

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-virtual-gpu-device-plugin
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T10:12:21+00:00

## Project purpose

The virtual device plugin for Kubernetes is a Daemonset that allows you to automatically:

## Why this project is used

AWS virtual gpu device plugin provides capability to use smaller virtual gpus for your machine learning inference workloads

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Go, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/NVIDIA/gpu-monitoring-tools, github.com/fsnotify/fsnotify, github.com/gogo/protobuf, golang.org/x/net, google.golang.org/genproto, google.golang.org/grpc, k8s.io/kubernetes
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, pkg/gpu/nvidia/nvidia.go, pkg/gpu/nvidia/server.go, pkg/gpu/nvidia/vgpumanager.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: * This solution is build on top of Volta Multi-Process Service(MPS). You can only use it on instances types with Tesla-V100 or newer. (Only Amazon EC2 P3 Instances and Amazon EC2 G4 Instances now)
- Limitations: * Virtual GPU device plugin by default set GPU compute mode to EXCLUSIVE_PROCESS which means GPU is assigned to MPS process, individual process threads can submit work to GPU concurrently via MPS server. This GPU can not be used for other purpose.
- Limitations: * Virtual GPU device plugin only on single physical GPU instance like P3.2xlarge if you request k8s.amazonaws.com/vgpu more than 1 in the workloads.
- Limitations: * Virtual GPU device plugin can not work with Nvidia device plugin together. You can label nodes and use selector to install Virtual GPU device plugin.

## Evidence and provenance

- README: https://github.com/awslabs/aws-virtual-gpu-device-plugin/blob/master/README.md
- README SHA: 12d2b25b833b25b9fbe7245f7fb3b3bac04af808
- Manifests: Dockerfile, go.mod, examples/Dockerfile
- Sampled source files: main.go, pkg/gpu/nvidia/nvidia.go, pkg/gpu/nvidia/server.go, pkg/gpu/nvidia/vgpumanager.go
- Git tree state: captured
- Evidence fingerprint: 2756de1f7a76ac82984ede707e501b04df113957402abc55fd3b9faa144c4d65

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
