# Azure/AgentBaker

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/AgentBaker
- Default branch: dev
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-07T15:57:16+00:00

## Project purpose

AgentBaker provides components that build VM images and provision Kubernetes nodes in Azure.

## Why this project is used

Agent Baker is aiming to provide a centralized, portable k8s agent node provisioning lib as well as rich support on different OS image with optimized k8s binaries.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, PowerShell, Python, Groovy, Makefile, Roff, CUE, Dockerfile, C#, Batchfile, HCL
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Azure/agentbaker/aks-live-patching, github.com/Azure/azure-sdk-for-go/sdk/azcore, github.com/Azure/go-autorest, github.com/Azure/go-autorest/autorest/to, github.com/Masterminds/semver/v3, github.com/aws/aws-sdk-go-v2, github.com/barkimedes/go-deepcopy, github.com/clarketm/json, github.com/coreos/butane, github.com/coreos/go-json, github.com/coreos/go-semver, github.com/coreos/go-systemd/v22, github.com/coreos/ignition/v2, github.com/coreos/vcontext, github.com/fsnotify/fsnotify, github.com/google/go-cmp, github.com/inconshreveable/mousetrap, github.com/kr/pretty, github.com/nxadm/tail, github.com/onsi/ginkgo, github.com/onsi/gomega, github.com/pkg/errors, github.com/rogpeppe/go-internal, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stretchr/testify, github.com/urfave/cli/v3, github.com/vincent-petithory/dataurl, go.yaml.in/yaml/v3, golang.org/x/net, golang.org/x/sys, golang.org/x/text, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/check.v1, gopkg.in/tomb.v1, gopkg.in/yaml.v3, mvdan.cc/sh/v3
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/main.go, vhdbuilder/prefetch/cmd/main.go, aks-node-controller/main.go, e2e/kubelet/main.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/AgentBaker/blob/dev/README.md
- README SHA: 1e44a1837aa835fbb6e0fc797f8c28c90068aaf4
- Manifests: go.mod, Makefile, aks-live-patching/go.mod, aks-live-patching/Makefile, aks-node-controller/go.mod, aks-node-controller/Makefile
- Sampled source files: cmd/main.go, vhdbuilder/prefetch/cmd/main.go, aks-node-controller/main.go, e2e/kubelet/main.go
- Git tree state: captured
- Evidence fingerprint: d635c19456dad29af55d909895f208833a70c7ac46d2437e7aac75450618e00e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
