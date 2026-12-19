# siemens/wasm-micro-runtime

- Company: Siemens
- Account: Siemens
- Repository: https://github.com/siemens/wasm-micro-runtime
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T00:07:50+00:00

## Project purpose

WAMR has arrived to its new home. Honestly, you shouldn’t see much of a difference. Github’s tools mean that the repositories and forks you have of the WAMR project should continue to work with no changes. However, if you run into any difficulty at all the table below should help. – If you are still stuck, please do send us an email to this google message group and we’ll do our best to help.

## Why this project is used

WebAssembly Micro Runtime (WAMR)

## Core features

- Full compliant to the W3C Wasm MVP: Full compliant to the W3C Wasm MVP
  - Evidence: README.md#Key features
- Small runtime binary size (core vmlib on cortex-m4f with tail-call/bulk memory/shared memory support, text size from bloaty): Small runtime binary size (core vmlib on cortex-m4f with tail-call/bulk memory/shared memory support, text size from bloaty)
  - Evidence: README.md#Key features
- ~58.9K for fast interpreter: ~58.9K for fast interpreter
  - Evidence: README.md#Key features
- ~56.3K for classic interpreter: ~56.3K for classic interpreter
  - Evidence: README.md#Key features
- ~29.4K for aot runtime: ~29.4K for aot runtime
  - Evidence: README.md#Key features
- ~21.4K for libc-wasi library: ~21.4K for libc-wasi library
  - Evidence: README.md#Key features
- ~3.7K for libc-builtin library: ~3.7K for libc-builtin library
  - Evidence: README.md#Key features
- Near to native speed by AOT and JIT: Near to native speed by AOT and JIT
  - Evidence: README.md#Key features
- Self-implemented AOT module loader to enable AOT working on Linux, Windows, MacOS, Android, SGX and MCU systems: Self-implemented AOT module loader to enable AOT working on Linux, Windows, MacOS, Android, SGX and MCU systems
  - Evidence: README.md#Key features
- Choices of Wasm application libc support: the built-in libc subset for the embedded environment or WASI for the standard libc: Choices of Wasm application libc support: the built-in libc subset for the embedded environment or WASI for the standard libc
  - Evidence: README.md#Key features
- The simple C APIs to embed WAMR into host environment, see how to integrate WAMR and the API list: The simple C APIs to embed WAMR into host environment, see how to integrate WAMR and the API list
  - Evidence: README.md#Key features
- The mechanism to export native APIs to Wasm applications, see how to register native APIs: The mechanism to export native APIs to Wasm applications, see how to register native APIs
  - Evidence: README.md#Key features
- Multiple modules as dependencies, ref to document and sample: Multiple modules as dependencies, ref to document and sample
  - Evidence: README.md#Key features
- Multi-thread, pthread APIs and thread management, ref to document and sample: Multi-thread, pthread APIs and thread management, ref to document and sample
  - Evidence: README.md#Key features
- wasi-threads, ref to document and sample: wasi-threads, ref to document and sample
  - Evidence: README.md#Key features

## Technology stack

- Languages: C, C++, WebAssembly, Python, CMake, Shell, TypeScript, Assembly, Go, Makefile, Dockerfile, HTML, Batchfile, JavaScript, CSS, Rust
- Frameworks/libraries: Unknown / not established
- Dependency names: black, gcovr, nose, pycparser, pylint, requests
- Build/package tools: CMake configuration, Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: product-mini/platforms/alios-things/src/main.c, product-mini/platforms/zephyr/simple-file/src/main.c, product-mini/platforms/zephyr/simple-http/src/main.c, product-mini/platforms/zephyr/simple/src/main.c

## Setup and usage

- Getting started: - Build VM core and Build wamrc AOT compiler
- Getting started: - Build iwasm (mini product): Linux, SGX, MacOS and Windows
- Getting started: - Embed into C/C++, Embed into Python, Embed into Go, Embed in Rust
- Getting started: - Register native APIs for Wasm applications
- Getting started: - Build wamrc AOT compiler
- Getting started: - Build Wasm applications
- Getting started: - Port WAMR to a new platform
- Getting started: - VS Code development container

## Limitations and caveats

- Supported architectures and platforms: The WAMR VMcore supports the following architectures:
- Supported architectures and platforms: - ARM, THUMB (ARMV7 Cortex-M7 and Cortex-A15 are tested)
- Supported architectures and platforms: - AArch64 (Cortex-A57 and Cortex-A53 are tested)
- Supported architectures and platforms: - RISCV64, RISCV32 (RISC-V LP64 and RISC-V LP64D are tested)
- Supported architectures and platforms: The following platforms are supported, click each link below for how to build iwasm on that platform. Refer to WAMR porting guide for how to port WAMR to a new platform.
- Supported architectures and platforms: - Linux, Linux SGX (Intel Software Guard Extension), MacOS, Android, Windows, Windows (MinGW, MSVC)
- Supported architectures and platforms: - Zephyr, AliOS-Things, VxWorks, NuttX, RT-Thread, ESP-IDF(FreeRTOS)

## Evidence and provenance

- README: https://github.com/siemens/wasm-micro-runtime/blob/main/README.md
- README SHA: e5d72eb612f6c7f845aa74c7512767ea77c6d8f8
- Manifests: CMakeLists.txt, .devcontainer/Dockerfile, .devcontainer/requirements.txt, build-scripts/requirements.txt, wamr-compiler/CMakeLists.txt, wamr-wasi-extensions/CMakeLists.txt
- Sampled source files: product-mini/platforms/alios-things/src/main.c, product-mini/platforms/zephyr/simple-file/src/main.c, product-mini/platforms/zephyr/simple-http/src/main.c, product-mini/platforms/zephyr/simple/src/main.c
- Git tree state: captured
- Evidence fingerprint: 195d8a458829b70a9af09cf2baabcf09c4b75f68b575f9fd6c02aef6bd7ae13d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
