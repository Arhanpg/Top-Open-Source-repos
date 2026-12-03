---
repository: apple/container
url: https://github.com/apple/container
category: devops-cloud-infrastructure
subcategory: container-runtime
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, Package.swift, Apache-2.0 LICENSE and macOS/Apple Silicon requirements inspected
---

# apple/container

**GitHub:** [https://github.com/apple/container](https://github.com/apple/container)  
**Category:** DevOps, cloud and infrastructure / lightweight Linux container VMs for macOS  
**Default branch:** `main`  
**Audit status:** Manual static review of the Swift package layout, platform requirements, OCI image workflow and license. No macOS VM, container image or CLI command was run.

## Technology stack

- **Primary language:** Swift; `Package.swift` declares Swift tools version 6.2.
- **Platform:** macOS on Apple silicon; upstream README says the runtime is designed for macOS 26 or later.
- **Container model:** Linux containers run inside lightweight virtual machines on the Mac.
- **Image compatibility:** Consumes and produces OCI-compatible container images and works with standard container registries.
- **Low-level runtime:** Uses Apple's [Containerization](https://github.com/apple/containerization) Swift package for container, image and process management.
- **License:** Apache-2.0.

## Core features

- Creates and runs Linux containers as lightweight virtual machines on Apple silicon Macs.
- Pulls and runs OCI-compatible images from standard registries.
- Builds container images and can push them to registries.
- Provides a CLI and system service for managing container execution.
- Offers APIs and Swift packages for container commands, image management, networking, clusters, logging, persistence and runtime clients.
- Supports tutorial workflows for building and publishing container images.

## Why and how it is useful

Apple's `container` is useful for developers who need Linux container workflows on Apple silicon Macs while retaining a VM isolation boundary. It can serve as a local development alternative to traditional Docker Desktop/daemon-based setups for the supported macOS platform, especially when OCI image compatibility is important.

## Evidence and verification status

- [Upstream README](https://github.com/apple/container/blob/main/README.md)
- [Swift package manifest](https://github.com/apple/container/blob/main/Package.swift)
- [LICENSE](https://github.com/apple/container/blob/main/LICENSE)
- [BUILDING guide](https://github.com/apple/container/blob/main/BUILDING.md)
- Verified: Swift tools version, package products, Containerization dependency, OCI image support, Apple silicon requirement and Apache-2.0 license.
- **Platform caveat:** The README explicitly requires a Mac with Apple silicon and says the runtime is designed for macOS 26 or later; older macOS versions are not supported by maintainers. The Package.swift deployment platform declaration alone should not be used to infer the full runtime support matrix.
- **Product boundary:** This is not a general Linux container runtime for arbitrary hosts. On macOS it manages Linux VMs, so its behavior and resource model differ from a native Linux Podman/Docker engine.
- Not verified: build success, VM isolation, networking, filesystem sharing, performance, image build behavior or compatibility with a particular Mac.
