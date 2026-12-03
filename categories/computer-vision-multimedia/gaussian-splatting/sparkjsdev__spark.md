---
repository: sparkjsdev/spark
url: https://github.com/sparkjsdev/spark
category: computer-vision-multimedia
subcategory: gaussian-splatting
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, package.json, Rust/WASM build scripts and MIT LICENSE inspected
---

# sparkjsdev/spark

**GitHub:** [https://github.com/sparkjsdev/spark](https://github.com/sparkjsdev/spark)  
**Category:** Computer vision and multimedia / 3D Gaussian Splatting renderer  
**Default branch:** `main`  
**Audit status:** Manual static review of the Three.js renderer API, package/build scripts and license. No splat scene, WebGL device or Rust/WASM build was run.

## Technology stack

- **Primary framework:** Three.js renderer integration distributed as npm package `@sparkjsdev/spark`, version 2.4.0 in the inspected manifest.
- **Languages:** TypeScript/JavaScript plus a Rust component compiled to WebAssembly.
- **Build tooling:** npm, Vite, TypeScript and Cargo; `package.json` includes `build:wasm`, production/dev bundle and type-generation scripts.
- **Rendering:** WebGL2, Three.js scene graph, GPU shaders and splat/mesh rendering.
- **Peer dependency:** Three.js `>=0.180.0`; the README example pins Three.js 0.180.0.
- **License:** MIT.

## Core features

- Advanced 3D Gaussian Splatting renderer that integrates with the Three.js rendering pipeline.
- Supports multiple splat objects together with mesh-based objects, with depth/sorting behavior handled by the renderer.
- Reads common splat formats including PLY (including compressed variants), SPZ, SPLAT, KSPLAT and SOG, as listed in the README.
- Supports multiple simultaneous viewpoints, dynamic transforms, animation and real-time splat colour/displacement editing.
- Provides shader-graph capabilities for creating and editing splats on the GPU.
- Includes examples, browser demos, unit tests, browser tests and Rust tests in the repository.

## Why and how it is useful

Spark is useful for web applications that need interactive Gaussian-splat scenes in a Three.js environment. It adds splat-specific rendering to the established Three.js scene model, allowing developers to combine point-based radiance representations with conventional mesh objects and other 3D content.

## Evidence and verification status

- [Upstream README](https://github.com/sparkjsdev/spark/blob/main/README.md)
- [npm package manifest](https://github.com/sparkjsdev/spark/blob/main/package.json)
- [Rust/WASM build script](https://github.com/sparkjsdev/spark/blob/main/rust/build_wasm.js)
- [LICENSE](https://github.com/sparkjsdev/spark/blob/main/LICENSE)
- Verified: package name/version, Three.js peer dependency, supported splat-format list, renderer features, Rust/WASM build path and MIT license.
- **Toolchain caveat:** Building from source requires both the JavaScript toolchain and Rust/WASM components. The README's CDN example uses Spark 2.4.0 and Three.js 0.180.0; keep versions aligned with the selected package release.
- **Hardware caveat:** README describes broad WebGL2 device coverage and low-powered-device rendering. This audit did not independently test mobile GPU compatibility, scene-size limits or frame rates.
- Not verified: visual fidelity, depth sorting edge cases, WebGL device matrix, memory use, browser performance, unit/browser test results or production stability.
