---
repository: ladybirdbrowser/ladybird
url: https://github.com/LadybirdBrowser/ladybird
category: desktop-self-hosted
subcategory: browsers
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Cargo.toml, BSD-2-Clause LICENSE and browser process architecture documentation inspected
---

# ladybirdbrowser/ladybird

**GitHub:** [https://github.com/LadybirdBrowser/ladybird](https://github.com/LadybirdBrowser/ladybird)  
**Category:** Desktop and self-hosted software / independent web browser  
**Default branch:** `master`  
**Audit status:** Manual static review of the browser engine components, Rust/C++ workspace, architecture and license. No browser build or website compatibility test was run.

## Technology stack

- **Implementation:** C++ core libraries and a Rust workspace for bindings, services and platform components.
- **Build:** CMake and Cargo; root repository contains `CMakeLists.txt`, `Cargo.toml` and platform/build documentation.
- **Browser components:** LibWeb rendering engine, LibJS JavaScript engine, LibWasm, LibCrypto/LibTLS, LibHTTP, LibGfx, LibMedia and supporting system libraries.
- **Architecture:** Multi-process design with a UI process, WebContent renderers and helper processes for networking, image decoding, compositing and media.
- **Platforms:** README describes Linux and macOS releases; Windows can be run via WSL2.
- **License:** BSD 2-Clause.

## Core features

- Independent browser project implementing its own web-standard rendering and JavaScript engines.
- Uses separate renderer processes for sites, with sandboxing and out-of-process network/image-decoding components.
- Includes its own HTML/CSS rendering, JS, WebAssembly, graphics and media support libraries.
- Publishes alpha builds and provides source-build instructions and contributor documentation.
- Enables developers to study browser internals and contribute to an independently developed browser engine.

## Why and how it is useful

Ladybird is useful for users interested in an independent browser engine and for developers studying browser architecture, rendering, JavaScript, networking and process isolation. It is a browser project in active development rather than a mature replacement for all mainstream browsers today.

## Evidence and verification status

- [Upstream README](https://github.com/LadybirdBrowser/ladybird/blob/master/README.md)
- [Cargo workspace](https://github.com/LadybirdBrowser/ladybird/blob/master/Cargo.toml)
- [CMake build](https://github.com/LadybirdBrowser/ladybird/blob/master/CMakeLists.txt)
- [Process architecture](https://github.com/LadybirdBrowser/ladybird/blob/master/Documentation/ProcessArchitecture.md)
- [BSD 2-Clause LICENSE](https://github.com/LadybirdBrowser/ladybird/blob/master/LICENSE)
- Verified: alpha status warning, named engine components, multi-process design, OS guidance and BSD 2-Clause license.
- **Maturity caveat:** The README explicitly labels Ladybird alpha software and warns that some websites may not work and the browser may crash. Do not treat it as a stable daily-driver browser without testing the required sites and workflows.
- **Security caveat:** Process separation and sandboxing are architectural goals described by the project; this audit did not test sandbox containment or browser exploit resistance.
- Not verified: web compatibility, rendering correctness, security isolation, media support, performance or release stability.
