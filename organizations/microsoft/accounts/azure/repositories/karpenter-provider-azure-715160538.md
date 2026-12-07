# Azure/karpenter-provider-azure

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/karpenter-provider-azure](https://github.com/Azure/karpenter-provider-azure)
- Default branch: main
- README: [Open upstream README](https://github.com/Azure/karpenter-provider-azure/blob/main/README.md)
- README blob SHA: 40478f54d6d8c34813824b0f86f87bbae48c87ae
- README bytes captured: 19006
- README truncated at capture limit: False
- Repository ID: 715160538
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AKS Karpenter Provider

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:35:38+00:00

### Short excerpt (up to 300 words)

> Table of contents: Features The AKS Karpenter Provider Follow the instructions in The following AKS features

### README headings

- Features Overview
- Node Auto Provisioning (NAP) vs. Self-hosted Karpenter
- Node memory reservations
- Known limitations
- Installation (NAP)
- Installation (self-hosted Karpenter)
- Install utilities
- Create a cluster
- Configure Helm chart values
- Select version to install
- Download the template for the selected version
- use configure-values.sh to generate karpenter-values.yaml
- (in repo you can just do ./hack/deploy/configure-values.sh ${CLUSTER_NAME} ${RG})
- Install Karpenter
- Using Karpenter (self-hosted)
- Create NodePool
- Scale up deployment
- Scale down deployment
- Maintain spare capacity
- Delete Karpenter nodes manually
- Cleanup (self-hosted)
- Delete the cluster
- Source Attribution
- Community, discussion, contribution, and support

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Table of contents: Features

### Features and capabilities: Features Overview

> The AKS Karpenter Provider

### Getting started and usage: Installation (NAP)

> Follow the instructions in

### Limitations and security: Known limitations

> The following AKS features

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 7,677,537 |
| Shell | 82,078 |
| Makefile | 45,442 |
| Bicep | 8,851 |
| Go Template | 6,160 |
| Groovy | 1,918 |
| Dockerfile | 1,885 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- go.mod (capture: captured) — dependency clues: cel.dev/expr, dario.cat/mergo, github.com/Azure/aks-middleware, github.com/Azure/azure-kusto-go, github.com/Azure/azure-sdk-for-go, github.com/Azure/azure-sdk-for-go-extensions, github.com/Azure/azure-sdk-for-go/sdk/azcore, github.com/Azure/azure-sdk-for-go/sdk/azidentity, github.com/Azure/azure-sdk-for-go/sdk/internal, github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/authorization/armauthorization/v2, github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/compute/armcompute/v7, github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/compute/armrecommender, github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/computelimit/armcomputelimit, github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/containerregistry/armcontainerregistry, github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/containerservice/armcontainerservice/v6, github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/containerservice/armcontainerservice/v9, github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/keyvault/armkeyvault, github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/msi/armmsi, github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/network/armnetwork, github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/network/armnetwork/v12
- Makefile (capture: captured)
- .devcontainer/Dockerfile (capture: captured)
- charts/karpenter-crd/Chart.yaml (capture: captured)
- charts/karpenter/Chart.yaml (capture: captured)
- hack/go-helper-image/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 558
- Forks at capture: 154
- Last updated: 2026-12-05T09:06:44Z
- Last pushed: 2026-12-05T21:01:02Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/karpenter-provider-azure)
- [README](https://github.com/Azure/karpenter-provider-azure/blob/main/README.md)
- [Issues](https://github.com/Azure/karpenter-provider-azure/issues)
- [Releases](https://github.com/Azure/karpenter-provider-azure/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
