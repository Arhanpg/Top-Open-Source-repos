# aws/aws-nitro-enclaves-k8s-device-plugin

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-nitro-enclaves-k8s-device-plugin
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:37:13+00:00

## Project purpose

The Nitro Enclaves Device Plugin gives your pods and containers the ability to access the Nitro Enclaves device driver.\ The device plugin works with both Amazon EKS and self-managed Kubernetes nodes.\ AWS Nitro Enclaves is an Amazon EC2 capability that enables customers to create isolated compute environments to further protect and securely process highly sensitive data within their EC2 instances.

## Why this project is used

Nitro Enclaves Kubernetes Device Plugin

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Go Template, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/fsnotify/fsnotify, github.com/golang/glog, golang.org/x/net, golang.org/x/sys, golang.org/x/text, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, k8s.io/kubelet
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/k8s-device-plugin/k8s-device-plugin.go, cmd/k8s-device-plugin/k8s-device-plugin_test.go, pkg/config/config.go, pkg/config/config_test.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-nitro-enclaves-k8s-device-plugin/blob/main/README.md
- README SHA: 4b7976305205be0675c6da2ec404666b4916274f
- Manifests: go.mod, container/Dockerfile
- Sampled source files: cmd/k8s-device-plugin/k8s-device-plugin.go, cmd/k8s-device-plugin/k8s-device-plugin_test.go, pkg/config/config.go, pkg/config/config_test.go
- Git tree state: captured
- Evidence fingerprint: a401e0fe0803bfe6030b58ec9853da8a5cb95992917c75f25b755a1dd9b27b9e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
