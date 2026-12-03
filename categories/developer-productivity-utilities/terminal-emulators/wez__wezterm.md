---
repository: wezterm/wezterm
legacy_repository_slug: wez/wezterm
url: https://github.com/wezterm/wezterm
category: developer-productivity-utilities
subcategory: terminal-emulators
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: Canonical repository README, Cargo workspace, wezterm package and MIT LICENSE.md inspected
---

# wezterm/wezterm

**Current canonical repository:** [https://github.com/wezterm/wezterm](https://github.com/wezterm/wezterm)  
**Original catalogue slug:** `wez/wezterm`  
**Category:** Developer productivity and utilities / GPU-accelerated terminal emulator and multiplexer  
**Default branch:** `main`  
**Audit status:** Manual static review of the canonical repository after the project moved, including the Rust workspace, terminal/multiplexer crates and license notices. No terminal build or cross-platform test was run.

## Technology stack

- **Language/runtime:** Rust workspace with a large set of internal crates for the GUI, multiplexer, SSH client, terminal surface, escape parser and other services.
- **Application:** GPU-accelerated terminal emulator and multiplexer.
- **Build:** Cargo workspace; root `Cargo.toml` defines the application's supporting crates.
- **Capabilities:** Terminal UI, window/tab/pane management, SSH, shell integrations, configuration and programmable extensions.
- **License:** MIT for project source. Bundled JetBrains Mono, Noto Color Emoji, Roboto and Symbols Nerd Font Mono fonts have their own OFL 1.1 terms.

## Core features

- Provides a cross-platform terminal emulator written in Rust.
- Includes terminal multiplexing features such as tabs, panes and configurable layouts.
- Integrates SSH and local shell workflows.
- Supports Lua-based configuration and scripting.
- Provides a GPU-accelerated rendering path and a configurable modern terminal interface.
- Offers documentation, installation guides and community support channels.

## Why and how it is useful

WezTerm is useful for developers who want a configurable terminal emulator with integrated multiplexing and SSH workflows. It combines terminal rendering and session/window organization in one application while remaining scriptable through configuration.

## Evidence and verification status

- [Canonical upstream README](https://github.com/wezterm/wezterm/blob/main/README.md)
- [Rust workspace](https://github.com/wezterm/wezterm/blob/main/Cargo.toml)
- [Application package](https://github.com/wezterm/wezterm/blob/main/wezterm/Cargo.toml)
- [MIT LICENSE.md and bundled font notices](https://github.com/wezterm/wezterm/blob/main/LICENSE.md)
- Verified: canonical repository identity, Rust workspace, app feature positioning, MIT license and OFL 1.1 font notices.
- **Repository identity caveat:** The original `wez/wezterm` candidate now redirects to `wezterm/wezterm`; this dossier retains the historical slug in frontmatter to preserve the category mapping.
- **License caveat:** The project source is MIT, but included fonts have separate OFL 1.1 license terms. Review the relevant third-party notices when repackaging a binary.
- **Maintenance caveat:** README describes WezTerm as a spare-time project; consider the project's support channels and release cadence when selecting it for a managed fleet.
- Not verified: platform builds, rendering performance, SSH security, Lua extension safety, terminal compatibility or release stability.
