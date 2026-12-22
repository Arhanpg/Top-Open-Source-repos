# dotnet/emscripten

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/emscripten
- Default branch: dotnet/main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:49:22+00:00

## Project purpose

Main project page:

## Why this project is used

Emscripten: An LLVM-to-WebAssembly Compiler

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, C, JavaScript, Python, Assembly, Shell, PowerShell, CMake, NASL, HTML, Makefile, Batchfile, Roff, CSS, sed, C#
- Frameworks/libraries: Unknown / not established
- Dependency names: acorn, acorn-import-phases, google-closure-compiler, html-minifier-terser
- Build/package tools: CMake configuration, npm-compatible manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: tools/websocket_to_posix_proxy/src/main.cpp, src/audio_worklet.js, src/binaryDecode.js, src/build_as_worker.js

## Setup and usage

- Getting Started: For detailed instructions and tutorials, visit the Emscripten Website.
- Installation: There are two primary ways to install Emscripten:
- Installation: 1. **Using the Emscripten SDK (emsdk) (Recommended)**
- Installation: The easiest way to get started is by using the Emscripten SDK. Follow the instructions on the downloads page to install it.
- Installation: 2. **From a Git Checkout (Manual Installation)**
- Installation: If you have cloned the repository from Git, you can install the dependencies manually and then run the bootstrap script:
- Installation: For more details, see the developer guide.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/dotnet/emscripten/blob/dotnet/main/README.md
- README SHA: 656e778a1d9368e291395b79ee3eb85e27c426af
- Manifests: Makefile, package.json, pyproject.toml, third_party/ply/setup.py, tools/websocket_to_posix_proxy/CMakeLists.txt, system/lib/libc/musl/Makefile
- Sampled source files: tools/websocket_to_posix_proxy/src/main.cpp, src/audio_worklet.js, src/binaryDecode.js, src/build_as_worker.js
- Git tree state: captured
- Evidence fingerprint: 3ef441a9bd1fbf7ea06069382c085e7e7b1023db09255ab28a4b6bcee5cb1516

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
