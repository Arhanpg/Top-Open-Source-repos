---
repository: fastfetch-cli/fastfetch
url: https://github.com/fastfetch-cli/fastfetch
category: developer-productivity-utilities
subcategory: system-information
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, CMakeLists.txt, MIT LICENSE and platform support statement inspected
---

# fastfetch-cli/fastfetch

**GitHub:** [https://github.com/fastfetch-cli/fastfetch](https://github.com/fastfetch-cli/fastfetch)  
**Category:** Developer productivity and utilities / system information display  
**Default branch:** `dev`  
**Audit status:** Manual static review of the native system-information tool, CMake build configuration, platform support and license. No binary or platform-specific output was tested.

## Technology stack

- **Primary language:** C.
- **Build system:** CMake 3.21+; project version 2.72.0 in the inspected root build file.
- **Output:** Native command-line application with customizable modules, presets and output formatting.
- **Platforms:** README lists Linux, macOS, Windows 8.1+, Android, BSD variants, Haiku and SunOS/illumos/Solaris.
- **License:** MIT.

## Core features

- Displays system information in a terminal using a Neofetch-like presentation.
- Reports operating system, kernel, hardware, memory, display, packages, shell, terminal and other system details.
- Supports extensive customization and selectable modules.
- Includes presets, screenshots, completions and package-manager distribution metadata.
- Provides a fast native utility for interactive system diagnostics and terminal screenshots.

## Why and how it is useful

Fastfetch is useful for quickly inspecting system configuration or presenting a compact system summary in terminal sessions, support requests and shell startup displays. Its modular output can be tailored for different operating systems and hardware environments.

## Evidence and verification status

- [Upstream README](https://github.com/fastfetch-cli/fastfetch/blob/dev/README.md)
- [CMake build](https://github.com/fastfetch-cli/fastfetch/blob/dev/CMakeLists.txt)
- [MIT LICENSE](https://github.com/fastfetch-cli/fastfetch/blob/dev/LICENSE)
- [Documentation](https://github.com/fastfetch-cli/fastfetch/tree/dev/doc)
- Verified: C language/build, version 2.72.0, platform list and MIT license.
- **Platform caveat:** README says Fastfetch is actively tested on x86-64 and aarch64. Other platforms may work, but are not guaranteed to have equivalent coverage.
- **Version caveat:** The inspected default branch is `dev`; use a tagged release for reproducible packaging and verify the selected release's supported OS list.
- Not verified: module accuracy on every OS, package-manager detection, hardware coverage, performance or all platform build targets.
