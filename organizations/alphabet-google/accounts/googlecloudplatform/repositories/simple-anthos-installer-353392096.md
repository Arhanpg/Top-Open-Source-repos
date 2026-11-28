# GoogleCloudPlatform/simple-anthos-installer

- Company: Alphabet (Google)
- GitHub account: [https://github.com/GoogleCloudPlatform](https://github.com/GoogleCloudPlatform)
- Mapping status: official-project-linked
- Repository: [GoogleCloudPlatform/simple-anthos-installer](https://github.com/GoogleCloudPlatform/simple-anthos-installer)
- Default branch: main
- README: [Open upstream README](https://github.com/GoogleCloudPlatform/simple-anthos-installer/blob/main/README.md)
- README blob SHA: 6e9579c721318cdfa12db26945cf3799a8f26fae
- README bytes captured: 13194
- README truncated at capture limit: False
- Repository ID: 353392096
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A GitOps based Anthos Multi Cloud installer framework.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-28T17:05:55+00:00

### Short excerpt (up to 300 words)

> A GitOps based Anthos Following APIs are Enabled: Clean Upgrade and Uninstall

### README headings

- A Simple Anthos Installer
- 🥅  Goals
- ❓ What can it Install?
- 🚀 Quickest Quickstart
- 🤓  Quickstart (tested on Linux)
- 🖥️  Prepare
- Clone the repo
- Make sure authenticate with Application default login as this required for the google provider. See https://registry.terraform.io/providers/hashicorp/google/latest/docs/guides/provider_reference#authentication
- Setup Project Env variables
- Install kpt tool required for ASM install
- Specify the ACM repo to use. You can clone this one https://github.com/GoogleCloudPlatform/csp-config-management
- Create the GKE Resources
- Create the GKE Cluster with Workload Identity, GKE Connect(Hub), ACM and ASM enabled.
- Create EKS Resources
- Setup AWS credentials
- Create the EKS Cluster connected with GKE Connect(Hub) and ACM enabled.
- Detailed Instructions
- Pre-requisites
- Local Machine
- GCP Requirements
- Clone (or create) a git repo you want to use for ACM
- Detailed Usage
- 1. Create GKE Cluster on GCP
- ACM
- ASM
- 2. Create EKS Cluster on AWS
- Setup AWS credentials
- Create the EKS Cluster connected with GKE Connect(Hub) and ACM enabled.
- Login to the Cluster in GCP Console
- ACM

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: A Simple Anthos Installer

> A GitOps based Anthos

### Technology and requirements: GCP Requirements

> Following APIs are Enabled:

### Limitations and security: Known Issues

> Clean Upgrade and Uninstall

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 53,193 |
| Shell | 3,591 |
| Dockerfile | 1,871 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cloudbuild/simple-anthos-build/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 8
- Forks at capture: 9
- Last updated: 2023-05-26T07:27:49Z
- Last pushed: 2021-07-14T15:46:32Z
- Topics: acm, anthos-installer, gcp, gke-cluster, gke-resources

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/GoogleCloudPlatform/simple-anthos-installer)
- [README](https://github.com/GoogleCloudPlatform/simple-anthos-installer/blob/main/README.md)
- [Issues](https://github.com/GoogleCloudPlatform/simple-anthos-installer/issues)
- [Releases](https://github.com/GoogleCloudPlatform/simple-anthos-installer/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
