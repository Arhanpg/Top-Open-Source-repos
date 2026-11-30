# microsoft/cloud-hypervisor-craton

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/cloud-hypervisor-craton](https://github.com/microsoft/cloud-hypervisor-craton)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/cloud-hypervisor-craton/blob/main/README.md)
- README blob SHA: 5a27661a8e8390ae7b590394ce2fa51eeddc3202
- README bytes captured: 13947
- README truncated at capture limit: False
- Repository ID: 503932429
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This fork of Cloud Hypervisor contains code specific to the Azure Sphere project. Other development work should happen upstream.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-30T01:31:03+00:00

### Short excerpt (up to 300 words)

> 1. What is Cloud Below sections describe how Cloud Hypervisor supports the You need to install Please contact the maintainers

### README headings

- 1. What is Cloud Hypervisor?
- Objectives
- High Level
- Architectures
- Guest OS
- 2. Getting Started
- Preparation
- Install prerequisites
- Install build-essential, git, and qemu-img
- Install rust tool chain
- If you want to build statically linked binary please add musl target
- Clone and build
- We need to give the cloud-hypervisor binary the NET_ADMIN capabilities for it to set TAP interfaces up on the host.
- If you want to build statically linked binary
- Containerized builds and tests
- Run
- Cloud image
- Custom kernel and disk image
- Building your kernel
- Clone the Cloud Hypervisor Linux branch
- Use the cloud-hypervisor kernel config to build your kernel
- Disk image
- Booting the guest VM
- 3. Status
- Hot Plug
- Device Model
- TODO
- 4. `rust-vmm` project dependency
- Firecracker and crosvm
- 5. Community

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> 1. What is Cloud

### Getting started and usage: 2. Getting Started

> Below sections describe how

### Architecture and design: Architectures

> Cloud Hypervisor supports the

### Technology and requirements: Install prerequisites

> You need to install

### Limitations and security: Security issues

> Please contact the maintainers

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 3,290,207 |
| Shell | 60,343 |
| Dockerfile | 4,504 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Cargo.toml (capture: captured) — dependency clues: anyhow, api_client, clap, dirs, epoll, event_monitor, hypervisor, lazy_static, libc, log, net_util, option_parser, seccompiler, serde_json, signal-hook, test_infra, thiserror, vm-memory, vmm, vmm-sys-util
- acpi_tables/Cargo.toml (capture: captured) — dependency clues: vm-memory
- api_client/Cargo.toml (capture: captured) — dependency clues: vmm-sys-util
- arch/Cargo.toml (capture: captured) — dependency clues: acpi_tables, anyhow, byteorder, hypervisor, libc, linux-loader, log, serde, thiserror, versionize, versionize_derive, vm-memory, vm-migration, vmm-sys-util
- block_util/Cargo.toml (capture: captured) — dependency clues: io-uring, libc, log, qcow, thiserror, versionize, versionize_derive, vhdx, virtio-bindings, virtio-queue, vm-memory, vm-virtio, vmm-sys-util
- devices/Cargo.toml (capture: captured) — dependency clues: acpi_tables, anyhow, arch, bitflags, byteorder, epoll, hypervisor, libc, log, versionize, versionize_derive, vm-device, vm-memory, vm-migration, vmm-sys-util

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: True
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2025-11-25T19:22:09Z
- Last pushed: 2022-11-22T17:08:09Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/cloud-hypervisor-craton)
- [README](https://github.com/microsoft/cloud-hypervisor-craton/blob/main/README.md)
- [Issues](https://github.com/microsoft/cloud-hypervisor-craton/issues)
- [Releases](https://github.com/microsoft/cloud-hypervisor-craton/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
