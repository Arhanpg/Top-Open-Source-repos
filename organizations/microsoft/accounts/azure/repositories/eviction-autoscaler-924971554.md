# Azure/eviction-autoscaler

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/eviction-autoscaler](https://github.com/Azure/eviction-autoscaler)
- Default branch: main
- README: [Open upstream README](https://github.com/Azure/eviction-autoscaler/blob/main/README.md)
- README blob SHA: d66a553a6512eb13b346a78e1f3f07523de6c6b1
- README bytes captured: 50499
- README truncated at capture limit: False
- Repository ID: 924971554
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Scale pdb blocked deployments upon eviction/cordon

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:05:34+00:00

### Short excerpt (up to 300 words)

> Kubernetes (k8s) deployments already **Node Controller**: Signals eviction-autoscaler You can install Eviction-Autoscaler Docker kind for e2e The Dockerfile pins Microsoft

### README headings

- Eviction-Autoscaler
- Table of Contents
- Introduction
- Why Not Overprovision?
- Features
- Installation
- Prerequisites
- Install
- Install via Azure Kubernetes Extension RP
- 1. Register the Extensions Feature
- 2. Register the Kubernetes Configuration Provider
- 3. Create an AKS Cluster (example)
- 4. Deploy the Eviction-Autoscaler Extension
- Updating Controller Configuration
- Excluding Deployments from Automatic PDB Creation
- Deployments with MaxUnavailable
- Namespace Control: enabled_by_default Configuration
- Environment Variables
- Mode 1: `ENABLED_BY_DEFAULT=false` (Default)
- Mode 2: `ENABLED_BY_DEFAULT=true`
- Configuration Comparison
- Resource Cleanup and Deletion Behavior
- Controller-Owned Resources (created by eviction-autoscaler)
- PDB created by eviction-autoscaler
- metadata:
- annotations:
- ownedBy: EvictionAutoScaler
- ownerReferences:
- - apiVersion: apps/v1
- kind: Deployment

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Kubernetes (k8s) deployments already

### Features and capabilities: Features

> **Node Controller**: Signals eviction-autoscaler

### Getting started and usage: Install

> You can install Eviction-Autoscaler

### Technology and requirements: Prerequisites

> Docker kind for e2e

### Limitations and security: Security rebuild requirements

> The Dockerfile pins Microsoft

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 641,513 |
| Makefile | 11,181 |
| Shell | 9,930 |
| Go Template | 1,576 |
| Dockerfile | 1,497 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- go.mod (capture: captured) — dependency clues: github.com/Masterminds/semver/v3, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch/v5, github.com/expr-lang/expr, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonname, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading
- Makefile (capture: captured)
- helm/eviction-autoscaler/Chart.yaml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 9
- Forks at capture: 14
- Last updated: 2026-12-01T13:00:29Z
- Last pushed: 2026-12-02T20:25:58Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/eviction-autoscaler)
- [README](https://github.com/Azure/eviction-autoscaler/blob/main/README.md)
- [Issues](https://github.com/Azure/eviction-autoscaler/issues)
- [Releases](https://github.com/Azure/eviction-autoscaler/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
