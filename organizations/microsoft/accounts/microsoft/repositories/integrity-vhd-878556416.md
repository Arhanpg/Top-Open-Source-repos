# microsoft/integrity-vhd

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/integrity-vhd](https://github.com/microsoft/integrity-vhd)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/integrity-vhd/blob/main/README.md)
- README blob SHA: 6bfdbd64668b0702b4f226f400a4c756cd0d6903
- README bytes captured: 15492
- README truncated at capture limit: False
- Repository ID: 878556416
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Tooling to deterministically convert tar files in to files systems with integrity information.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T11:21:59+00:00

### Short excerpt (up to 300 words)

> dmverity-vhd is a command-line These require CimWriter.dll in This project requires Golang Security issues and bugs

### README headings

- integrity-vhd
- Overview
- Building
- Linux Binary
- Windows Binary
- Commands
- Usage Examples
- Global Flags
- `create` - Create Layer Files
- Linux Examples
- From container registry
- From tarball (OCI/Docker image tar)
- From local Docker daemon
- With separate hash device VHD
- With registry authentication
- Windows Examples
- From container registry
- From tarball (OCI image tar)
- Create Command Flags
- `roothash` - Compute Root Hashes
- Linux Examples
- From container registry
- From tarball
- From Docker daemon
- Windows Examples
- From container registry
- From tarball (shows individual layer hashes + merged hash for multi-layer images)
- Output Format
- Roothash Command Flags
- `hashlayer` - Hash Single Layer

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> dmverity-vhd is a command-line

### Getting started and usage: Windows Examples

> These require CimWriter.dll in

### Technology and requirements: Dependencies

> This project requires Golang

### Limitations and security: Reporting Security Issues

> Security issues and bugs

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 118,809 |
| PowerShell | 91 |
| Shell | 86 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- go.mod (capture: captured) — dependency clues: github.com/Microsoft/go-winio, github.com/Microsoft/hcsshim, github.com/cespare/xxhash/v2, github.com/containerd/cgroups/v3, github.com/containerd/errdefs, github.com/containerd/errdefs/pkg, github.com/containerd/stargz-snapshotter/estargz, github.com/containerd/typeurl/v2, github.com/cpuguy83/go-md2man/v2, github.com/distribution/reference, github.com/docker/cli, github.com/docker/distribution, github.com/docker/docker, github.com/docker/docker-credential-helpers, github.com/docker/go-connections, github.com/docker/go-units, github.com/felixge/httpsnoop, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/gogo/protobuf
- vendor/go.opencensus.io/Makefile (capture: captured)
- vendor/go.opentelemetry.io/otel/Makefile (capture: captured)
- vendor/go.opentelemetry.io/otel/requirements.txt (capture: captured) — dependency clues: codespell
- vendor/github.com/distribution/reference/Makefile (capture: captured)
- vendor/github.com/felixge/httpsnoop/Makefile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: NOASSERTION
- Stars at capture: 10
- Forks at capture: 3
- Last updated: 2026-10-14T15:03:12Z
- Last pushed: 2026-11-20T22:44:17Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/integrity-vhd)
- [README](https://github.com/microsoft/integrity-vhd/blob/main/README.md)
- [Issues](https://github.com/microsoft/integrity-vhd/issues)
- [Releases](https://github.com/microsoft/integrity-vhd/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
