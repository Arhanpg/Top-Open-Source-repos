---
repository: unioslo/osp-cli-rs
url: https://github.com/unioslo/osp-cli-rs
category: developer-productivity-utilities
subcategory: rust-cli-tools
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Cargo.toml, GPL-3.0 LICENSE and library/API structure inspected
---

# unioslo/osp-cli-rs

**GitHub:** [https://github.com/unioslo/osp-cli-rs](https://github.com/unioslo/osp-cli-rs)  
**Category:** Developer productivity and utilities / structured-data CLI and REPL framework  
**Default branch:** `main`  
**Audit status:** Manual static review of the Rust CLI/REPL, crate metadata, embedded-library API and license. No OSP data source or shell workflow was queried.

## Technology stack

- **Language/runtime:** Rust 2024; `Cargo.toml` declares Rust 1.99 and crate version 1.5.1.
- **Distribution:** Crates.io package `osp-cli`, executable `osp`.
- **CLI/REPL:** Clap, Reedline, Crossterm, terminal rendering and completion dependencies.
- **Data/query:** Serde/JSON, TOML, jaq JSON-query libraries and a small pipeline DSL.
- **Library support:** Exposes a Rust library for building site-specific command-line tools.
- **License:** GNU General Public License v3.0 (GPL-3.0).

## Core features

- Provides a command-line tool and interactive REPL for querying and managing structured data.
- Combines command execution, interactive history, completion and inline help.
- Supports layered configuration, multiple output/render formats and a small pipeline DSL.
- Includes external command plugins and examples for extending the CLI.
- Can be used directly as an `osp` executable or embedded as a library to build a custom CLI.

## Why and how it is useful

OSP CLI is useful for developers who need a reusable interactive command-line shell around structured infrastructure data. Its command/configuration model and REPL components can also be embedded into specialized site or organization tooling.

## Evidence and verification status

- [Upstream README](https://github.com/unioslo/osp-cli-rs/blob/main/README.md)
- [Cargo manifest](https://github.com/unioslo/osp-cli-rs/blob/main/Cargo.toml)
- [GPL-3.0 LICENSE](https://github.com/unioslo/osp-cli-rs/blob/main/LICENSE)
- [API documentation](https://docs.rs/osp-cli)
- Verified: crate version, Rust edition/toolchain, dependency families, CLI/REPL features, library mode and GPL-3.0 license.
- **Toolchain caveat:** The inspected manifest declares Rust 1.99, a recent compiler requirement. Check the release's stated MSRV and your toolchain before installing or embedding the crate.
- **License caveat:** GPL-3.0 applies to this project; review its terms before incorporating the library into a proprietary distributed application.
- Not verified: CLI execution, plugin loading, shell completion, data pipeline semantics, embedding compatibility or performance.
