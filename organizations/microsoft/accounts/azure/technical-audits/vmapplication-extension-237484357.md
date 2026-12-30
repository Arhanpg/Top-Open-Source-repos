# Azure/VMApplication-Extension

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/VMApplication-Extension
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T21:03:19+00:00

## Project purpose

VMApplication extension is responsible for managing the lifecycle of VMApplication packages on Azure VMs and scalesets. This extension in automatically deployed to Azure VMs and scalesets when a VMApp is added to the VM or scaleset configuration. It requires the VM or scaleset to have the VM Agent enabled.

## Why this project is used

Code for the VMApplication extension

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, PowerShell, Makefile, Python, Shell, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Azure/azure-extension-platform, github.com/ahmetalpbalkan/go-httpbin, github.com/ahmetb/go-httpbin, github.com/andybalholm/brotli, github.com/gorilla/mux, github.com/pkg/errors, github.com/stretchr/testify, go.yaml.in/yaml/v3, golang.org/x/net, golang.org/x/sys
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: launcher/main.go, main/main.go, pkg/utils/status.go, pkg/utils/status_test.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/VMApplication-Extension/blob/master/README.md
- README SHA: e334b5f890d29c0254adae43a73dd2711fae84ba
- Manifests: go.mod, Makefile
- Sampled source files: launcher/main.go, main/main.go, pkg/utils/status.go, pkg/utils/status_test.go
- Git tree state: captured
- Evidence fingerprint: c707858ef6f61dc74489b502982e18ccd0e4a818099b8af1d0966f70ad0d5632

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
