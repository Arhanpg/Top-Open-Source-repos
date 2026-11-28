# google/kube-startup-cpu-boost

- Company: Alphabet (Google)
- GitHub account: [https://github.com/google](https://github.com/google)
- Mapping status: verified
- Repository: [google/kube-startup-cpu-boost](https://github.com/google/kube-startup-cpu-boost)
- Default branch: main
- README: [Open upstream README](https://github.com/google/kube-startup-cpu-boost/blob/main/README.md)
- README blob SHA: 9009594d9088ddc14b096131b8e7e73a7342d8b5
- README bytes captured: 17867
- README truncated at capture limit: False
- Repository ID: 682598796
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Kube Startup CPU Boost is a controller that increases CPU resource requests and limits during Kubernetes workload startup time

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-28T20:20:46+00:00

### Short excerpt (up to 300 words)

> The primary use cases kubectl apply -f https://github.com/google/kube-startup-cpu-boost/releases/download/v0.21.6/manifests.yaml **Requires Kubernetes 1.33 or

### README headings

- Kube Startup CPU Boost
- Table of contents
- Description
- Installation
- Prerequisites
- Install with manifests file
- Install with Kustomize
- Install with Helm
- Installation on a GKE cluster
- Running HA setup
- Helm
- Kustomize
- Usage
- Features
- [Boost behavior] container restarts
- [Boost target] Pod label selector
- [Boost resources] container matcher
- [Boost resources] percentage increase
- [Boost resources] fixed target
- [Boost duration] fixed time
- [Boost duration] Pod condition
- Configuration
- Metrics
- Scraping: Google Cloud Managed Service for Prometheus
- Side Effects
- Runtime ergonomics
- Cluster Autoscaler
- CPU limits removal
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Description

> The primary use cases

### Getting started and usage: Install with manifests file

> kubectl apply -f https://github.com/google/kube-startup-cpu-boost/releases/download/v0.21.6/manifests.yaml

### Technology and requirements: Prerequisites

> **Requires Kubernetes 1.33 or

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 322,709 |
| Makefile | 9,693 |
| Java | 8,443 |
| Dockerfile | 3,230 |
| Python | 2,796 |
| Go Template | 1,932 |
| JavaScript | 433 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- go.mod (capture: captured) — dependency clues: github.com/Masterminds/semver/v3, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch/v5, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils
- Makefile (capture: captured)
- demo-app/Dockerfile (capture: captured)
- demo-app/pom.xml (capture: captured) — dependency clues: h2, micrometer-registry-prometheus, spring-boot-maven-plugin, spring-boot-starter-actuator, spring-boot-starter-data-jpa, spring-boot-starter-jdbc, spring-boot-starter-parent, spring-boot-starter-test, spring-boot-starter-web, spring-demo-app
- charts/kube-startup-cpu-boost/Chart.yaml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 673
- Forks at capture: 46
- Last updated: 2026-11-19T15:17:06Z
- Last pushed: 2026-11-20T13:22:52Z
- Topics: cpu-boost, kubernetes, kubernetes-operator

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/google/kube-startup-cpu-boost)
- [README](https://github.com/google/kube-startup-cpu-boost/blob/main/README.md)
- [Issues](https://github.com/google/kube-startup-cpu-boost/issues)
- [Releases](https://github.com/google/kube-startup-cpu-boost/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
