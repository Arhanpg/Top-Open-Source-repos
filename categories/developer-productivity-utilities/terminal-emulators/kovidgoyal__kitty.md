---
repository: kovidgoyal/kitty
url: https://github.com/kovidgoyal/kitty
category: developer-productivity-utilities
subcategory: terminal-emulators
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README.asciidoc, docs/index.rst, setup.py and GPL-3.0 LICENSE inspected
---

# kovidgoyal/kitty

**GitHub:** [https://github.com/kovidgoyal/kitty](https://github.com/kovidgoyal/kitty)  
**Category:** Developer productivity and utilities / GPU-based terminal emulator and multiplexer  
**Default branch:** `master`  
**Audit status:** Manual static review of the terminal emulator, Python extension model, documentation entrypoints and GPL license. No terminal binary or kitten extension was built or run.

## Technology stack

- **Implementation:** C/C++-oriented native terminal application with Python-based tooling, configuration helpers and “kittens” extensions.
- **Build:** Custom setup/build scripts with platform-specific compilation.
- **Rendering:** GPU-based terminal rendering with graphics and keyboard protocol support.
- **Documentation:** Root `README.asciidoc` and Sphinx/reStructuredText documentation under `docs/`.
- **Platforms:** Documentation lists Linux, macOS and several BSD variants.
- **License:** GNU General Public License v3.0 (GPL-3.0).

## Core features

- Provides a fast, feature-rich, cross-platform terminal emulator.
- Supports GPU rendering, images/animations, font ligatures, emoji and configurable font substitution.
- Provides programmable tabs, splits, window layouts and scrollback navigation.
- Supports remote control from scripts or shell commands.
- Extends functionality through Python-based kittens and startup session definitions.
- Includes terminal graphics and keyboard protocol extensions designed to add capabilities to terminal applications.

## Why and how it is useful

Kitty is useful for terminal-heavy workflows that benefit from GPU rendering, advanced layouts, scripting and modern terminal protocol features. Its built-in multiplexer-like tabs/splits and extension model can reduce the need for several separate terminal utilities.

## Evidence and verification status

- [Upstream README.asciidoc](https://github.com/kovidgoyal/kitty/blob/master/README.asciidoc)
- [Documentation index](https://github.com/kovidgoyal/kitty/blob/master/docs/index.rst)
- [Build/setup script](https://github.com/kovidgoyal/kitty/blob/master/setup.py)
- [GPL-3.0 LICENSE](https://github.com/kovidgoyal/kitty/blob/master/LICENSE)
- Verified: GPU-based terminal positioning, docs feature catalogue, extension/remote-control interfaces and GPL-3.0 license.
- **Documentation-path caveat:** The root README is `README.asciidoc`, not `README.md`; the main documentation entrypoint is `docs/index.rst`.
- **License caveat:** GPL-3.0 applies to Kitty's source; review bundled fonts, libraries and other third-party components under their own licenses.
- Not verified: renderer performance, terminal protocol interoperability, extension security, platform compatibility or build reproducibility.
