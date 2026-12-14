# SAP-cloud-infrastructure/webhook-injector

- Company: SAP
- GitHub account: [https://github.com/SAP-cloud-infrastructure](https://github.com/SAP-cloud-infrastructure)
- Mapping status: official-directory-listed
- Repository: [SAP-cloud-infrastructure/webhook-injector](https://github.com/SAP-cloud-infrastructure/webhook-injector)
- Default branch: main
- README: [Open upstream README](https://github.com/SAP-cloud-infrastructure/webhook-injector/blob/main/README.md)
- README blob SHA: 4b35dd1c09b4c329e59c82c4214dfeb716492765
- README bytes captured: 30670
- README truncated at capture limit: False
- Repository ID: 1171117741
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A Kubernetes controller that runs as a sidecar to webhook servers, managing the lifecycle of webhook configurations and TLS certificates for remote or local clusters.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-14T05:19:22+00:00

### Short excerpt (up to 300 words)

> SPDX-FileCopyrightText: 2026 SAP SE **Automatic Certificate Management**: Generates webhook-injector runs as a Go 1.26+ Kubernetes 1.29+

### README headings

- webhook-injector
- Features
- Architecture
- Quick Start
- Prerequisites
- Build
- Sidecar Deployment
- Certificate Management
- Configuration
- Gardener Seed Deployment
- Direct-Apply (GRM-free) Patch Mode
- Metrics
- Alerts
- Certificate expiry (alertable signal: time-to-expiry of the live cert)
- Propagation chain (alertable signal: caBundle is not reaching the consumer)
- Configuration safety
- Operational concerns during maintenance windows
- Testing
- Unit tests
- E2E integration tests (creates kind clusters, tests multi-cluster setup)
- Manual E2E workflow
- Development
- Docker
- Deployment
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> SPDX-FileCopyrightText: 2026 SAP SE

### Features and capabilities: Features

> **Automatic Certificate Management**: Generates

### Architecture and design: Architecture

> webhook-injector runs as a

### Technology and requirements: Prerequisites

> Go 1.26+ Kubernetes 1.29+

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 463,160 |
| Makefile | 15,813 |
| Shell | 5,514 |
| Dockerfile | 3,297 |
| Nix | 375 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- go.mod (capture: captured) — dependency clues: github.com/andybalholm/brotli, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/gardener/gardener/pkg/apis, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/google/btree, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/uuid, github.com/josharian/intern
- Makefile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Unknown
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-05T12:34:08Z
- Last pushed: 2026-12-12T22:53:01Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/SAP-cloud-infrastructure/webhook-injector)
- [README](https://github.com/SAP-cloud-infrastructure/webhook-injector/blob/main/README.md)
- [Issues](https://github.com/SAP-cloud-infrastructure/webhook-injector/issues)
- [Releases](https://github.com/SAP-cloud-infrastructure/webhook-injector/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
