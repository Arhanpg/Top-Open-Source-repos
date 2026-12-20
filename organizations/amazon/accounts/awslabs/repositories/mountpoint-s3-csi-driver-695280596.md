# awslabs/mountpoint-s3-csi-driver

- Company: Amazon
- GitHub account: [https://github.com/awslabs](https://github.com/awslabs)
- Mapping status: official-directory-listed
- Repository: [awslabs/mountpoint-s3-csi-driver](https://github.com/awslabs/mountpoint-s3-csi-driver)
- Default branch: main
- README: [Open upstream README](https://github.com/awslabs/mountpoint-s3-csi-driver/blob/main/README.md)
- README blob SHA: 9eabe81dbefe2b026343413d3465e06ebb990636
- README bytes captured: 12062
- README truncated at capture limit: False
- Repository ID: 695280596
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Built on Mountpoint for Amazon S3, the Mountpoint CSI driver presents an Amazon S3 bucket as a storage volume accessible by containers in your Kubernetes cluster.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-20T21:04:40+00:00

### Short excerpt (up to 300 words)

> The Mountpoint for Amazon **Static Provisioning** - Associate The S3 CSI Driver The Mountpoint for S3

### README headings

- Mountpoint for Amazon S3 CSI Driver
- Overview
- Features
- Installation
- Container Images
- Releases
- Unstable Releases
- Support
- Compatibility
- Distros Support Matrix
- Documentation
- Contributing
- Security
- Code of conduct
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> The Mountpoint for Amazon

### Features and capabilities: Features

> **Static Provisioning** - Associate

### Getting started and usage: Installation

> The S3 CSI Driver

### Limitations and security: Compatibility

> The Mountpoint for S3

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 911,645 |
| Shell | 56,352 |
| Makefile | 10,304 |
| Dockerfile | 7,959 |
| Python | 5,646 |
| HCL | 4,090 |
| Mustache | 3,599 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- go.mod (capture: captured) — dependency clues: github.com/armon/circbuf, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/container-storage-interface/spec, github.com/davecgh/go-spew, github.com/ebitengine/purego, github.com/emicklei/go-restful/v3
- Makefile (capture: captured)
- charts/aws-mountpoint-s3-csi-driver/Chart.yaml (capture: captured)
- tests/e2e-kubernetes/go.mod (capture: captured) — dependency clues: cel.dev/expr, cyphar.com/go-pathrs, dario.cat/mergo, github.com/Azure/go-ansiterm, github.com/BurntSushi/toml, github.com/JeffAshton/win_pdh, github.com/MakeNowJust/heredoc, github.com/Masterminds/goutils, github.com/Masterminds/semver/v3, github.com/Masterminds/sprig/v3, github.com/Masterminds/squirrel, github.com/Microsoft/go-winio, github.com/Microsoft/hnslib, github.com/NYTimes/gziphandler, github.com/antlr4-go/antlr/v4, github.com/asaskevich/govalidator, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials
- tests/e2e-kubernetes/scripts/eks-addon/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 450
- Forks at capture: 95
- Last updated: 2026-12-14T11:32:23Z
- Last pushed: 2026-12-19T06:10:56Z
- Topics: aws, csi-driver, filesystem, fuse, kubernetes, s3

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/awslabs/mountpoint-s3-csi-driver)
- [README](https://github.com/awslabs/mountpoint-s3-csi-driver/blob/main/README.md)
- [Issues](https://github.com/awslabs/mountpoint-s3-csi-driver/issues)
- [Releases](https://github.com/awslabs/mountpoint-s3-csi-driver/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
