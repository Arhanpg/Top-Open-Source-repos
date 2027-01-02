# Azure/aks-amlfs-tuner

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/aks-amlfs-tuner
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:34:48+00:00

## Project purpose

A lightweight Kubernetes DaemonSet that applies Lustre client tuning parameters on Azure Kubernetes Service (AKS) nodes that mount an Azure Managed Lustre (AMLFS) file system through the Azure Lustre CSI driver.

## Why this project is used

This repository contains an AKS Daemonset for custom client parameters tuning on AKS

## Core features

- **Declarative tuning** — parameters are defined in a single ConfigMap and applied cluster-wide.: **Declarative tuning** — parameters are defined in a single ConfigMap and applied cluster-wide.
  - Evidence: README.md#Features
- **Per-device-type configuration** — nested config supports multiple Lustre client target types (mdc, osc, ...), each with its own tunables.: **Per-device-type configuration** — nested config supports multiple Lustre client target types (mdc, osc, ...), each with its own tunables.
  - Evidence: README.md#Features
- **Targeted application** — only devices whose connection NID matches a configured MGS IP address are tuned.: **Targeted application** — only devices whose connection NID matches a configured MGS IP address are tuned.
  - Evidence: README.md#Features
- **Continuous reconciliation** — re-applies on a configurable interval and auto-reloads when the ConfigMap changes, with no pod restart.: **Continuous reconciliation** — re-applies on a configurable interval and auto-reloads when the ConfigMap changes, with no pod restart.
  - Evidence: README.md#Features
- **Idempotent & cached** — a per-pod cache avoids redundant lctl set_param calls; the cache is invalidated automatically when the configuration changes.: **Idempotent & cached** — a per-pod cache avoids redundant lctl set_param calls; the cache is invalidated automatically when the configuration changes.
  - Evidence: README.md#Features
- **Multi-OS** — separate DaemonSets for Ubuntu 22.04 (jammy) and Ubuntu 24.04 (noble) node pools.: **Multi-OS** — separate DaemonSets for Ubuntu 22.04 (jammy) and Ubuntu 24.04 (noble) node pools.
  - Evidence: README.md#Features

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Quick start: 1. **Configure** the MGS IP address(es) and the parameters you want in configmap.yaml:
- Quick start: max_mod_rpcs_in_flight: 4
- Quick start: max_rpcs_in_flight: 16
- Quick start: max_pages_per_rpc: 128
- Quick start: max_rpcs_in_flight: 8
- Quick start: max_pages_per_rpc: 128
- Quick start: 2. **Deploy** with Kustomize:
- Quick start: Or apply the manifests individually:

## Limitations and caveats

- Security: See SECURITY.md for information on reporting security vulnerabilities.

## Evidence and provenance

- README: https://github.com/Azure/aks-amlfs-tuner/blob/main/README.md
- README SHA: 55a23fe4ffb934fca7a5559343ee608c45a71906
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 88bb706d5d8c2125684680c7113f16fdd31759a5efe9e22c729327987023f0ad

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
