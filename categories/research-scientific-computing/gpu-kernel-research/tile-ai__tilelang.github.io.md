---
repository: tile-ai/tilelang.github.io
url: https://github.com/tile-ai/tilelang.github.io
category: research-scientific-computing
subcategory: gpu-kernel-research
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_docs_only
audit_date: 2026-12-04
verification_scope: GitHub root inventory and generated Sphinx index/installation HTML inspected; no source documentation, build manifest or root LICENSE found
---

# tile-ai/tilelang.github.io

**GitHub:** [https://github.com/tile-ai/tilelang.github.io](https://github.com/tile-ai/tilelang.github.io)  
**Category:** Research and scientific computing / TileLang compiler documentation  
**Default branch:** `main`  
**Audit status:** Static documentation-site review. The inspected repository contains generated Sphinx HTML for TileLang 0.1.16; it does not contain the TileLang compiler implementation or the original documentation source/build configuration.

## Technology stack

- **Project type:** Published static documentation website.
- **Documentation generator/theme:** Generated with Sphinx 8.1.3 and the Furo 2025.12.19 theme, as stated in the HTML pages.
- **Documentation version:** Site title identifies TileLang 0.1.16.
- **Artifacts:** Static HTML, search index, generated API pages, images, stylesheets and tutorials.
- **License/build:** No root LICENSE, README, Sphinx configuration, requirements file or Makefile was found in the inspected root inventory.
- **Related implementation:** The compiler/runtime source is maintained in the separate [TileLang repository](https://github.com/tile-ai/TileLang).

## Core features

- Publishes TileLang installation instructions and getting-started material.
- Includes programming guides, tutorials, developer/compiler internals, runtime internals and generated API references.
- Organizes documentation for GPU kernel programming and TileLang's language/compiler workflow.
- Provides a version-labelled reference site for the TileLang project.
- Acts as a user/developer documentation front end; it is not a compiler binary, kernel runtime or source-code repository.

## Why and how it is useful

This repository is useful as a versioned reference when learning how to install and use TileLang, author GPU kernels and understand compiler/runtime internals. The installation page and programming guides can support research into GPU DSLs and kernel generation, while implementation or reproducible experiments should be based on the separate TileLang source repository.

## Evidence and verification status

- [Published documentation index](https://github.com/tile-ai/tilelang.github.io/blob/main/index.html)
- [Installation guide](https://github.com/tile-ai/tilelang.github.io/blob/main/get_started/Installation.html)
- [Related TileLang source repository](https://github.com/tile-ai/TileLang)
- Verified: generated Sphinx/Furo metadata, documentation version 0.1.16, static site artifacts and topic hierarchy visible in the generated documentation.
- **Source boundary:** Only generated HTML/assets were found in the root listing; the Sphinx source tree, build manifest and license were not present in the inspected snapshot.
- **Version caveat:** The site labels its content TileLang 0.1.16. Confirm that the selected compiler/runtime checkout matches this documentation version.
- **License caveat:** No site-repository license was found. Do not infer reuse permission for the docs or assets; also check the source project's license for copied implementation examples.
- Not verified: documentation completeness, build reproducibility, source/API parity, installation success, compiler correctness or GPU performance.
