# NVIDIA/kata-containers

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/kata-containers
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T23:58:29+00:00

## Project purpose

Welcome to Kata Containers!

## Why this project is used

Kata containers is an implementation of lightweight Virtual Machines (VMs) that feel and perform like containers, but provide the workload isolation and security advantages of VMs.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, Go, Shell, Logos, Makefile, Go Template, Open Policy Agent, Dockerfile, Python, C
- Frameworks/libraries: Unknown / not established
- Dependency names: CairoSVG, click, github.com/cpuguy83/go-md2man, github.com/davecgh/go-spew, github.com/mattn/go-runewidth, github.com/olekukonko/tablewriter, github.com/pmezard/go-difflib, github.com/rivo/uniseg, github.com/russross/blackfriday, github.com/russross/blackfriday/v2, github.com/sirupsen/logrus, github.com/stretchr/testify, github.com/urfave/cli, golang.org/x/sys, gopkg.in/yaml.v2, gopkg.in/yaml.v3, idna, mkdocs-awesome-nav, mkdocs-glightbox, mkdocs-macros-plugin, mkdocs-materialx, mkdocs-open-in-new-tab, mkdocs-redirects, pillow, pymdown-extensions
- Build/package tools: Cargo manifest, Docker build configuration, Go module manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/agent/policy/src/lib.rs, src/agent/rustjail/src/cgroups/fs/mod.rs, src/agent/rustjail/src/cgroups/mod.rs, src/agent/rustjail/src/cgroups/systemd/interface/mod.rs

## Setup and usage

- Getting started: New to Kata Containers? Start with the
- Getting started: Quick Start Guide to learn the basics and run your
- Getting started: first workload, then see the installation guide.

## Limitations and caveats

- Platform support: Kata Containers currently runs on 64-bit systems supporting the following
- Platform support: | Architecture | Virtualization technology |
- Platform support: | x86_64, amd64 | Intel VT-x, AMD SVM |
- Platform support: | aarch64 ("arm64")| ARM Hyp |
- Platform support: | ppc64le | IBM Power |
- Platform support: | s390x | IBM Z & LinuxONE SIE |

## Evidence and provenance

- README: https://github.com/NVIDIA/kata-containers/blob/main/README.md
- README SHA: 2e6c3ab5dc3d42e6934c724c5de99553a9091870
- Manifests: Cargo.toml, Makefile, docs/Dockerfile, docs/Makefile, docs/requirements.txt, tests/go.mod
- Sampled source files: src/agent/policy/src/lib.rs, src/agent/rustjail/src/cgroups/fs/mod.rs, src/agent/rustjail/src/cgroups/mod.rs, src/agent/rustjail/src/cgroups/systemd/interface/mod.rs
- Git tree state: captured
- Evidence fingerprint: b74141f08a3cfe46b365c82012f49e9c9a5926c47b596570f0240e7bd7a3f817

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
