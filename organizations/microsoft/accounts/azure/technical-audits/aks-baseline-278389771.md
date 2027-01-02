# Azure/aks-baseline

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/aks-baseline
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:40:08+00:00

## Project purpose

This reference implementation demonstrates the *recommended starting (baseline) infrastructure architecture* for a general purpose AKS cluster. This implementation and document is meant to guide an interdisciplinary team or multiple distinct teams like networking, security and development through the process of getting this general purpose baseline infrastructure deployed and understanding the components of it.

## Why this project is used

This is the Azure Kubernetes Service (AKS) Baseline Cluster reference implementation as produced by the Microsoft Azure Architecture Center.

## Core features

- BYO Kubelet Identity: BYO Kubelet Identity
  - Evidence: README.md#Preview and additional features
- Planned maintenance window: Planned maintenance window
  - Evidence: README.md#Preview and additional features
- BYO CNI (--network-plugin none): BYO CNI (--network-plugin none)
  - Evidence: README.md#Preview and additional features
- Simplified application autoscaling with Kubernetes Event-driven Autoscaling (KEDA) add-on: Simplified application autoscaling with Kubernetes Event-driven Autoscaling (KEDA) add-on
  - Evidence: README.md#Preview and additional features

## Technology stack

- Languages: Bicep, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: saveenv.sh

## Setup and usage

No setup information established.

## Limitations and caveats

- Azure platform: - System and user node pool separation
- Azure platform: - AKS-managed Microsoft Entra ID integration
- Azure platform: - Microsoft Entra ID-backed Kubernetes RBAC (*local user accounts disabled*)
- Azure platform: - Azure Monitor for containers
- Azure platform: - Azure virtual networks (hub-spoke)
- Azure platform: - Azure Firewall managed egress
- Azure platform: - Azure Application Gateway (WAF)
- Azure platform: - AKS-managed internal load balancers

## Evidence and provenance

- README: https://github.com/Azure/aks-baseline/blob/main/README.md
- README SHA: c916f1fb7f79a1b258f7dd26b198fea92da00e21
- Manifests: none
- Sampled source files: saveenv.sh
- Git tree state: captured
- Evidence fingerprint: 6d046ee6807d3fbe2f6c2d97db2fb2427373c75f0165b0e218056b99e245c180

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
