# Azure/AKSInvestigator

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/AKSInvestigator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-29T15:09:00+00:00

## Project purpose

AKS Investigator is an AI-powered troubleshooting agent for AKS/Kubernetes clusters: it deploys HolmesGPT — which investigates incidents, analyzes cluster state, and surfaces root causes — into your cluster, bundled with an in-cluster LLM so it works out of the box with no external model or API key required. It packages the upstream HolmesGPT Helm chart (tracked verbatim) and layers an AKS-specific Saturn vLLM add-on on top, so you can helm install and start diagnosing immediately, or bring your own model when you'd rather use an external provider.

## Why this project is used

AKS Investigator is an AI-powered troubleshooting agent for AKS/Kubernetes clusters: it deploys HolmesGPT — which investigates incidents, analyzes cluster state, and surfaces root causes — into your cluster, bundled with an in-cluster LLM so it works out of the box with no external model or API key required. It packages the upstream HolmesGPT Helm chart (tracked verbatim) and layers an AKS-specific Saturn vLLM add-on on top, so you can helm install and start diagnosing immediately, or bring your own model when you'd rather use an external provider.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Go Template, Go, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: kubectl-plugin/main.go, kubectl-plugin/tools/check-binary/main.go, kubectl-plugin/exec_unix.go, kubectl-plugin/exec_windows.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/AKSInvestigator/blob/main/README.md
- README SHA: bf56e7946dbeb5818f57e2c78b8a6d8215ce4125
- Manifests: kubectl-plugin/go.mod, docker/saturn-model/Dockerfile
- Sampled source files: kubectl-plugin/main.go, kubectl-plugin/tools/check-binary/main.go, kubectl-plugin/exec_unix.go, kubectl-plugin/exec_windows.go
- Git tree state: captured
- Evidence fingerprint: b3d25812af9e07ca590de22c542e0bc0ce61bfe2771c4c1a20a5818233dbf761

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
