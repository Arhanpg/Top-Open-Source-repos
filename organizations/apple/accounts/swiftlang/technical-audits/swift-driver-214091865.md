# swiftlang/swift-driver

- Company: Apple
- Account: swiftlang
- Repository: https://github.com/swiftlang/swift-driver
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T08:59:50+00:00

## Project purpose

Swift's compiler driver is a program that coordinates the compilation of Swift source code into various compiled results: executables, libraries, object files, Swift modules and interfaces, etc. It is the program one invokes from the command line to build Swift code (i.e., swift or swiftc) and is often invoked on the developer's behalf by a build system such as the Swift Package Manager or Swift Build.

## Why this project is used

Swift compiler driver reimplementation in Swift

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Swift, Python, C, CMake, C++
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Sources/makeOptions/main.cpp, .github/scripts/prebuild.sh, Package.swift, Sources/CSwiftScan/CSwiftScanImpl.c

## Setup and usage

- Getting Started: The preferred way to build swift-driver is to use the Swift package manager.
- Getting Started: On most platforms you can build using:
- Getting Started: However, on Windows, because Swift Package Manager does not differentiate between C/C++ and Swift targets and uses the Swift driver as the linker driver we must link in the Swift runtime into all targets manually:
- Getting Started: swift build -Xlinker "%SDKROOT%\usr\lib\swift\windows\x86_64\swiftCore.lib"
- Getting Started: To use a locally-built swift-driver in place of the existing Swift driver, create a symbolic link from swift and swiftc to swift-driver:
- Getting Started: ln -s /path/to/built/swift-driver $SOME_PATH/swift
- Getting Started: ln -s /path/to/built/swift-driver $SOME_PATH/swiftc
- Getting Started: Swift packages can be built with the new Swift driver by overriding SWIFT_EXEC to refer to the swiftc symbolic link created above and SWIFT_DRIVER_SWIFT_FRONTEND_EXEC to refer to the original swift-frontend, e.g.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/swiftlang/swift-driver/blob/main/README.md
- README SHA: 51c56ae07caa4fa180b5c661099d9e651390e918
- Manifests: CMakeLists.txt, Sources/CMakeLists.txt, cmake/modules/CMakeLists.txt, Sources/CSwiftScan/CMakeLists.txt, Sources/makeOptions/CMakeLists.txt, Sources/swift-build-sdk-interfaces/CMakeLists.txt
- Sampled source files: Sources/makeOptions/main.cpp, .github/scripts/prebuild.sh, Package.swift, Sources/CSwiftScan/CSwiftScanImpl.c
- Git tree state: captured
- Evidence fingerprint: ecd5f76eb8ad74a80260211b17489beacbb64e00daded5b4e9534e675bf86626

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
