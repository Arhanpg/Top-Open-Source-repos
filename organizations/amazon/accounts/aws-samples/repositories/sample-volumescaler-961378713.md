# aws-samples/sample-volumeScaler

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-volumeScaler](https://github.com/aws-samples/sample-volumeScaler)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-volumeScaler/blob/main/README.md)
- README blob SHA: 13f9fc18e3d3b1ad72bada1935a21efe3e63c32e
- README bytes captured: 8296
- README truncated at capture limit: False
- Repository ID: 961378713
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:32:57+00:00

### Short excerpt (up to 300 words)

> git clone git@github.com:aws-samples/sample-volumeScaler.git cd Kubernetes 1.17+ (EKS, GKE,

### README headings

- VolumeScaler
- current challenges
- How VolumeScaler works
- Prerequisites
- Installation
- Install with kubectl
- Install with Helm
- Deploying on k3s
- Install k3s
- Pull the VolumeScaler image
- Deploy VolumeScaler
- Verify the DaemonSet is running
- Create a test PVC and VolumeScaler CR
- Write data to trigger threshold detection
- After ~60s, check usage status
- Deploying on Minikube
- Start minikube
- Enable the CSI hostpath driver addon
- Patch the CSI StorageClass to allow volume expansion
- Deploy VolumeScaler
- Verify the DaemonSet is running
- Create a test PVC (using csi-hostpath-sc) and VolumeScaler CR
- Write data to trigger threshold
- After ~60s, check usage and scaling status
- Testing
- How It Works
- 1. VolumeScaler
- 2. Monitoring Utilization
- 3. Scaling PVC
- 4. Reaching Max Size

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install with kubectl

> git clone git@github.com:aws-samples/sample-volumeScaler.git cd

### Technology and requirements: Prerequisites

> Kubernetes 1.17+ (EKS, GKE,

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 60,597 |
| Makefile | 5,971 |
| Python | 4,448 |
| TeX | 3,412 |
| Go Template | 1,832 |
| Mermaid | 1,575 |
| Dockerfile | 879 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- go.mod (capture: captured) — dependency clues: github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch, github.com/go-logr/logr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/gogo/protobuf, github.com/golang/groupcache, github.com/golang/protobuf, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/gofuzz, github.com/google/uuid, github.com/imdario/mergo, github.com/josharian/intern, github.com/json-iterator/go, github.com/mailru/easyjson, github.com/modern-go/concurrent, github.com/modern-go/reflect2
- makefile (capture: captured)
- charts/volumescaler/Chart.yaml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 4
- Forks at capture: 2
- Last updated: 2026-05-16T10:11:30Z
- Last pushed: 2026-07-03T05:00:53Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-volumeScaler)
- [README](https://github.com/aws-samples/sample-volumeScaler/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-volumeScaler/issues)
- [Releases](https://github.com/aws-samples/sample-volumeScaler/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
