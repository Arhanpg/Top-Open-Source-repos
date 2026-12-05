# microsoft/kubernetes-developer-cluster-kubeadm

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/kubernetes-developer-cluster-kubeadm](https://github.com/microsoft/kubernetes-developer-cluster-kubeadm)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/kubernetes-developer-cluster-kubeadm/blob/main/README.md)
- README blob SHA: 49eb449d1f68dcd8a459a3e5d96d7f85ae3dfffa
- README bytes captured: 7565
- README truncated at capture limit: False
- Repository ID: 339544764
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Build a Kubernetes developer cluster on an Azure VM using kubeadm

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T22:32:15+00:00

### Short excerpt (up to 300 words)

> sed -i "s/^plugins=($/plugins=(\n kubectl/g" Bash or Windows cmd

### README headings

- Creating a Kubernetes Dev Cluster
- More Information
- Prerequisites
- Host VM Requirements
- Setup
- Login to Azure
- login to Azure (if necessary)
- select subscription (if necesary)
- Installation (bash)
- change your resource group name and location if desired
- Create a resource group
- download setup script
- replace user name
- create an Ubuntu VM and install k8s
- save IP address into the AKDC_IP env var
- delete SSH rule
- For more security, replace --source-address-prefixes * with your IP or CIDR
- create SSH rule on port 2222
- (optional) open NodePort range on NSG
- SSH into the VM
- Installation (Windows cmd)
- change your resource group name and location if desired
- Create a resource group
- download setup script
- create an Ubuntu VM and install k8s
- save IP address into the AKDC_IP env var
- delete SSH rule
- For more security, replace --source-address-prefixes * with your IP or CIDR
- create SSH rule on port 2222
- (optional) open NodePort range on NSG

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: (optional) install oh-my-bash kubectl aliases

> sed -i "s/^plugins=($/plugins=(\n kubectl/g"

### Technology and requirements: Prerequisites

> Bash or Windows cmd

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 8,149 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 4
- Forks at capture: 4
- Last updated: 2026-10-03T21:26:42Z
- Last pushed: 2021-04-18T21:23:01Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/kubernetes-developer-cluster-kubeadm)
- [README](https://github.com/microsoft/kubernetes-developer-cluster-kubeadm/blob/main/README.md)
- [Issues](https://github.com/microsoft/kubernetes-developer-cluster-kubeadm/issues)
- [Releases](https://github.com/microsoft/kubernetes-developer-cluster-kubeadm/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
