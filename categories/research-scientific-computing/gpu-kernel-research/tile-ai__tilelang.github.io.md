---
repository: tile-ai/tilelang.github.io
url: https://github.com/tile-ai/tilelang.github.io
category: research-scientific-computing
subcategory: gpu-kernel-research
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_readme_only
audit_date: 2026-12-04
verification_scope: Root file inventory and generated index.html inspected; no README, source/build manifest or LICENSE found
---

# tile-ai/tilelang.github.io

**GitHub:** [https://github.com/tile-ai/tilelang.github.io](https://github.com/tile-ai/tilelang.github.io)  
**Category:** Research and scientific computing / TileLang documentation website  
**Default branch:** `main`  
**Audit status:** Documentation-only review. The repository root contains a generated static documentation site; no root README, application source/build manifest or LICENSE was found in the inspected listing.

## Technology stack

- **Project type:** Published static documentation site for TileLang.
- **Generated documentation:** Root `index.html` identifies Sphinx 8.1.3 and Furo 2025.12.19 as the documentation generator/theme.
- **Documented version:** The generated home page identifies TileLang 0.1.16 documentation.
- **Content areas:** Getting started, installation, developer guides, compiler internals, runtime internals, programming guides, tutorials and API references.
- **Runtime/build manifest:** No software runtime or build/package manifest was present in the inspected root listing.
- **License:** No root LICENSE was found; redistribution terms for the generated site and its assets are not established by the files reviewed.

## Core features

- Hosts the generated documentation for the TileLang GPU-kernel programming language/compiler project.
- Organizes installation guides, programming examples, tutorials and developer/compiler/runtime internals.
- Provides static search/index pages and generated API documentation.
- Serves as a documentation companion to the TileLang implementation repository; it is not the compiler/runtime itself.

## Why and how it is useful

This repository is useful as a published reference for learning and using TileLang, including kernel programming and compiler/runtime concepts. Developers looking for executable compiler code should use the main TileLang repository; this repository is the rendered documentation output.

## Evidence and verification status

- [Repository root](https://github.com/tile-ai/tilelang.github.io/tree/main)
- [Generated documentation home page](https://github.com/tile-ai/tilelang.github.io/blob/main/index.html)
- [TileLang implementation repository](https://github.com/tile-ai/tilelang)
- Verified: static documentation inventory, Sphinx/Furo generator metadata and TileLang documentation version shown in the generated HTML.
- **License caveat:** No root LICENSE was found in the inspected listing. Do not assume the generated HTML, images, bundled JavaScript or documentation text inherits the implementation repository's license without checking their notices.
- Not verified: source documentation build, link health, content completeness, compatibility with current TileLang releases or deployment process.
