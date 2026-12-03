---
repository: alacritty/alacritty
url: https://github.com/alacritty/alacritty
category: developer-productivity-utilities
subcategory: terminal-emulators
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Cargo workspace, alacritty/Cargo.toml and Apache-2.0 license file inspected
---

# alacritty/alacritty

**GitHub:** [https://github.com/alacritty/alacritty](https://github.com/alacritty/alacritty)  
**Category:** Developer productivity and utilities / GPU-accelerated terminal emulator  
**Default branch:** `master`  
**Audit status:** Manual static review of the Rust terminal emulator, OpenGL requirements, configuration model and license metadata. No terminal build or graphics benchmark was run.

## Technology stack

- **Language/runtime:** Rust 2024; workspace requires Rust 1.85.0.
- **Application package:** `alacritty`, version 0.18.0-dev in the inspected package manifest.
- **Rendering:** OpenGL-based terminal rendering through the cross-platform windowing and graphics stack.
- **Workspace:** Alacritty application, terminal core, configuration and derive crates.
- **Platform support:** BSD, Linux, macOS and Windows.
- **License:** Apache-2.0 as declared in the application package manifest and the repository's Apache license file.

## Core features

- Provides a fast, cross-platform terminal emulator with sensible defaults and configurable behavior.
- Uses GPU-accelerated rendering and integrates with external applications rather than reimplementing shell, multiplexing or command-line tools.
- Supports configurable fonts, colors, window behavior, scrollback and keyboard bindings.
- Provides precompiled releases and package-manager installation options.
- Uses a TOML configuration file with documented search locations.

## Why and how it is useful

Alacritty is useful for developers who want a lightweight terminal emulator with GPU rendering and a relatively focused feature set. It is designed to work alongside shell multiplexers, editors and other terminal tools rather than providing all terminal workflow functions itself.

## Evidence and verification status

- [Upstream README](https://github.com/alacritty/alacritty/blob/master/README.md)
- [Cargo workspace](https://github.com/alacritty/alacritty/blob/master/Cargo.toml)
- [Application package manifest](https://github.com/alacritty/alacritty/blob/master/alacritty/Cargo.toml)
- [Apache license file](https://github.com/alacritty/alacritty/blob/master/LICENSE-APACHE)
- Verified: README beta status, Rust workspace/toolchain, package version snapshot, supported operating systems, OpenGL ES 2.0 baseline and Apache-2.0 package license.
- **Maturity caveat:** README labels Alacritty as beta software, noting that some features are missing and bugs remain despite daily-driver use by many people.
- **Version caveat:** The inspected source branch labels the application 0.18.0-dev. Use release builds for stable deployment and review the current feature/support documentation before switching from another terminal.
- Not verified: rendering performance, text/font compatibility, GPU driver behavior, terminal-protocol compatibility or build success on any specific OS.
