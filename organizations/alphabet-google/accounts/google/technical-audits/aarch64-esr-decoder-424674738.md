# google/aarch64-esr-decoder

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/aarch64-esr-decoder
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T01:56:33+00:00

## Project purpose

A small utility for decoding aarch64 ESR register values.

## Why this project is used

A utility for decoding aarch64 ESR register values.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, HTML, JavaScript, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @wasm-tool/wasm-pack-plugin, @webassemblyjs/ast, @webassemblyjs/wasm-edit, @webassemblyjs/wasm-parser, aarch64-esr-decoder, bit_field, console_error_panic_hook, copy-webpack-plugin, quick-xml, rimraf, serde, serde_json, thiserror, wasm-bindgen, wasm-bindgen-test, web-sys, webpack, webpack-cli, webpack-dev-server
- Build/package tools: Cargo manifest, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aarch64-esr-web/src/lib.rs, arm-sysregs-json/src/lib.rs, arm-sysregs-xml/src/lib.rs, src/esr/mod.rs

## Setup and usage

- Usage: Install a Debian package from the
- Usage: latest release, install with
- Usage: cargo install aarch64-esr-decoder, or
- Usage: For the command-line version, just pass the ESR value you're interested in as a parameter, in
- Usage: decimal or hexadecimal:
- Usage: $ aarch64-esr-decoder 0x96000050
- Usage: ESR 0x00000000000000000000000096000050:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/aarch64-esr-decoder/blob/main/README.md
- README SHA: 7cc01cd7980cc638cc5f23aca0186dfecb86c264
- Manifests: Cargo.toml, aarch64-esr-web/Cargo.toml, aarch64-esr-web/package.json, arm-sysregs-json/Cargo.toml, arm-sysregs-xml/Cargo.toml
- Sampled source files: aarch64-esr-web/src/lib.rs, arm-sysregs-json/src/lib.rs, arm-sysregs-xml/src/lib.rs, src/esr/mod.rs
- Git tree state: captured
- Evidence fingerprint: 78a9347d6b31c43bf477135cf646a21eecbee2969c9fe39d7f97294b179315e4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
