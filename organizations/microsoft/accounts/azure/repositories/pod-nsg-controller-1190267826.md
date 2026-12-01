# Azure/pod-nsg-controller

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/pod-nsg-controller](https://github.com/Azure/pod-nsg-controller)
- Default branch: main
- README: [Open upstream README](https://github.com/Azure/pod-nsg-controller/blob/main/README.md)
- README blob SHA: 26ab02f9c2e8b7db0dca17497d89d6602aa10a8c
- README bytes captured: 6160
- README truncated at capture limit: False
- Repository ID: 1190267826
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This repository contains a Kubernetes controller that manages Azure Network Security Groups (NSGs) for pods by dynamically allocating pods to Application Security Groups (ASGs). These Dynamic ASGs are referenced in NSG rules to enable pod‑level network security for workloads running on self-managed K8s and Azure Kubernetes Service (AKS).

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T04:50:38+00:00

### Short excerpt (up to 300 words)

> In Kubernetes clusters running **Dynamic ASG allocation** — make undeploy 1. The controller watches Go 1.23+ A Kubernetes

### README headings

- Pod NSG Controller
- Overview
- How It Works
- Key Features
- Prerequisites
- Getting Started
- Build
- Run Locally (against a cluster)
- Ensure your kubeconfig points to the target cluster
- Deploy to Cluster
- Build and push the container image
- Deploy the controller
- Uninstall
- User Guides
- Configuration
- Project Structure
- Development
- Run tests
- Run linter
- Generate manifests and code
- Contributing
- Support
- License
- Data Collection
- Trademarks

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> In Kubernetes clusters running

### Features and capabilities: Key Features

> **Dynamic ASG allocation** —

### Getting started and usage: Uninstall

> make undeploy

### Architecture and design: How It Works

> 1. The controller watches

### Technology and requirements: Prerequisites

> Go 1.23+ A Kubernetes

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 2,057,557 |
| Shell | 95,999 |
| Makefile | 4,077 |
| Dockerfile | 359 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- go.mod (capture: captured) — dependency clues: github.com/Azure/azure-sdk-for-go/sdk/azcore, github.com/Azure/azure-sdk-for-go/sdk/azidentity, github.com/Azure/azure-sdk-for-go/sdk/internal, github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/network/armnetwork/v6, github.com/AzureAD/microsoft-authentication-library-for-go, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch/v5, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/gogo/protobuf, github.com/golang-jwt/jwt/v5, github.com/golang/groupcache
- Makefile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 1
- Forks at capture: 2
- Last updated: 2026-10-06T23:00:02Z
- Last pushed: 2026-10-06T23:12:04Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/pod-nsg-controller)
- [README](https://github.com/Azure/pod-nsg-controller/blob/main/README.md)
- [Issues](https://github.com/Azure/pod-nsg-controller/issues)
- [Releases](https://github.com/Azure/pod-nsg-controller/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
