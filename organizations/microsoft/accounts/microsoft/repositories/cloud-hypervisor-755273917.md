# microsoft/cloud-hypervisor

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/cloud-hypervisor](https://github.com/microsoft/cloud-hypervisor)
- Default branch: msft-main-3.0
- README: [Open upstream README](https://github.com/microsoft/cloud-hypervisor/blob/msft-main-3.0/README.md)
- README blob SHA: dcd630f4e54787b4a228c7caf435a1454098763d
- README bytes captured: 15249
- README truncated at capture limit: False
- Repository ID: 755273917
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This repository contains code that's not yet upstreamed or Microsoft specific. Please contribute directly to the upstream project.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-30T01:30:14+00:00

### Short excerpt (up to 300 words)

> 1. What is Cloud The following sections describe Cloud Hypervisor supports the AArch64 servers (recommended) or Please contact the maintainers

### README headings

- 1. What is Cloud Hypervisor?
- Objectives
- High Level
- Architectures
- Guest OS
- 2. Getting Started
- Prerequisites for AArch64
- Host OS
- Use Pre-built Binaries
- Packages
- Building from Source
- Booting Linux
- Firmware Booting
- Custom Kernel and Disk Image
- Building your Kernel
- Clone the Cloud Hypervisor Linux branch
- Use the x86-64 cloud-hypervisor kernel config to build your kernel for x86-64
- Use the AArch64 cloud-hypervisor kernel config to build your kernel for AArch64
- Do native build of the x86-64 kernel
- Do native build of the AArch64 kernel
- Disk image
- Booting the guest VM
- 3. Status
- Hot Plug
- Device Model
- Roadmap
- 4. Relationship with _Rust VMM_ Project
- Differences with Firecracker and crosvm
- 5. Community
- Contribute

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> 1. What is Cloud

### Getting started and usage: 2. Getting Started

> The following sections describe

### Architecture and design: Architectures

> Cloud Hypervisor supports the

### Technology and requirements: Prerequisites for AArch64

> AArch64 servers (recommended) or

### Limitations and security: Security issues

> Please contact the maintainers

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 4,005,375 |
| Shell | 71,285 |
| Dockerfile | 6,272 |
| Python | 5,977 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Cargo.toml (capture: captured) — dependency clues: anyhow, api_client, clap, dhat, dirs, epoll, event_monitor, hypervisor, libc, log, net_util, once_cell, option_parser, regex, seccompiler, serde_json, signal-hook, test_infra, thiserror, tpm
- api_client/Cargo.toml (capture: captured) — dependency clues: thiserror, vmm-sys-util
- arch/Cargo.toml (capture: captured) — dependency clues: anyhow, byteorder, hypervisor, libc, linux-loader, log, serde, thiserror, uuid, vm-memory, vm-migration, vmm-sys-util
- block/Cargo.toml (capture: captured) — dependency clues: byteorder, crc-any, io-uring, libc, log, remain, serde, smallvec, thiserror, uuid, virtio-bindings, virtio-queue, vm-memory, vm-virtio, vmm-sys-util
- devices/Cargo.toml (capture: captured) — dependency clues: acpi_tables, anyhow, arch, bitflags, byteorder, event_monitor, hypervisor, libc, log, num_enum, pci, serde, thiserror, tpm, vm-allocator, vm-device, vm-memory, vm-migration, vmm-sys-util
- event_monitor/Cargo.toml (capture: captured) — dependency clues: flume, libc, once_cell, serde, serde_json

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: True
- Disabled: False
- Licence SPDX: Unknown
- Stars at capture: 11
- Forks at capture: 7
- Last updated: 2026-10-26T16:54:07Z
- Last pushed: 2026-11-17T20:11:51Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/cloud-hypervisor)
- [README](https://github.com/microsoft/cloud-hypervisor/blob/msft-main-3.0/README.md)
- [Issues](https://github.com/microsoft/cloud-hypervisor/issues)
- [Releases](https://github.com/microsoft/cloud-hypervisor/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
