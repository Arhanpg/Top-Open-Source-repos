# swiftlang/vscode-swift

- Company: Apple
- Account: swiftlang
- Repository: https://github.com/swiftlang/vscode-swift
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T09:41:25+00:00

## Project purpose

This extension adds language support for Swift to Visual Studio Code, providing a seamless experience for developing Swift applications on macOS, Linux and Windows. It brings editing, building, debugging, testing and documentation tools for Swift together in one place.

## Why this project is used

Visual Studio Code Extension for Swift

## Core features

- **Language features**: code completion, jump to definition, find all references, symbol search, inline errors with fix-its, inlay hints and compiler educational: **Language features**: code completion, jump to definition, find all references, symbol search, inline errors with fix-its, inlay hints and compiler educational notes, powered by SourceKit-LSP. Also includes syntax highlighting for .swift.gyb and DocC .tutorial files.
  - Evidence: README.md#Features
- **Automatic tasks**: build, run and clean tasks for every product in your package, plus tasks for command plugins.: **Automatic tasks**: build, run and clean tasks for every product in your package, plus tasks for command plugins.
  - Evidence: README.md#Features
- **Project Panel**: browse dependencies, targets, tasks, snippets and playgrounds, and run them with one click.: **Project Panel**: browse dependencies, targets, tasks, snippets and playgrounds, and run them with one click.
  - Evidence: README.md#Features
- **Debugging**: launch configurations are generated automatically for LLDB DAP, and you can attach to a running process.: **Debugging**: launch configurations are generated automatically for LLDB DAP, and you can attach to a running process.
  - Evidence: README.md#Features
- **Testing**: run and debug Swift Testing and XCTest tests from the Test Explorer or code lenses, collect code coverage, and rerun tests multiple times or until : **Testing**: run and debug Swift Testing and XCTest tests from the Test Explorer or code lenses, collect code coverage, and rerun tests multiple times or until they fail.
  - Evidence: README.md#Features
- **Documentation live preview**: preview DocC documentation side by side with your code as you write it.: **Documentation live preview**: preview DocC documentation side by side with your code as you write it.
  - Evidence: README.md#Features
- **Toolchain management**: switch between installed toolchains, install new ones with swiftly, and pick up .swift-version files automatically.: **Toolchain management**: switch between installed toolchains, install new ones with swiftly, and pick up .swift-version files automatically.
  - Evidence: README.md#Features
- **Dev Containers**: develop inside a container with the Swift toolchain and extension preconfigured.: **Dev Containers**: develop inside a container with the Swift toolchain and extension preconfigured.
  - Evidence: README.md#Features

## Technology stack

- Languages: TypeScript, Swift, JavaScript, Shell, PowerShell, Dockerfile, C++, CMake, C
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration, Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/process-list/index.ts, src/sourcekit-lsp/extensions/index.ts, scripts/lib/utilities.ts, src/askpass/askpass-main.ts

## Setup and usage

- Getting started: 1. Install Swift on your machine.
- Getting started: 2. Install the Swift extension from the Visual Studio Code Marketplace or Open VSX. This also installs the LLDB DAP extension, which the Swift extension uses for debugging.
- Getting started: 3. Open a folder that contains a Package.swift file, or run **Swift: Create New Project...** from the Command Palette.
- Getting started: The welcome walkthrough guides you through the main features the first time you install the extension. For a longer introduction, read the getting started guide on swift.org.
- Getting started: > **Note:** Most features of the extension only work with projects that build with Swift Package Manager. These projects have a Package.swift file in their root folder. Support for Xcode projects (.xcodeproj) is limited.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/swiftlang/vscode-swift/blob/main/README.md
- README SHA: a4acbaf9292f10cdbf013a53ea820a797756f2a7
- Manifests: package.json, .devcontainer/Dockerfile, assets/test/cmake-compile-flags/CMakeLists.txt, assets/test/cmake/CMakeLists.txt
- Sampled source files: src/process-list/index.ts, src/sourcekit-lsp/extensions/index.ts, scripts/lib/utilities.ts, src/askpass/askpass-main.ts
- Git tree state: captured
- Evidence fingerprint: 1b677ff093c76f679284cb410297caa43116bd25198029344b1ee02a87d722bb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
