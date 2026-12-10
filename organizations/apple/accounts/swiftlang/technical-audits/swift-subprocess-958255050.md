# swiftlang/swift-subprocess

- Company: Apple
- Account: swiftlang
- Repository: https://github.com/swiftlang/swift-subprocess
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-10T13:13:55+00:00

## Project purpose

Subprocess is a cross-platform Swift package for launching subprocesses, built from the ground up with Swift concurrency.

## Why this project is used

Subprocess is a cross-platform package for spawning processes in Swift.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Swift, C, Shell, CMake, PowerShell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Package.swift, scripts/prep-linux-swift.sh, scripts/test-using-qemu.sh, Sources/_SubprocessCShims/include/process_shims.h

## Setup and usage

- Getting Started: To use Subprocess in a SwiftPM project, add it as a package dependency in your Package.swift:
- Getting Started: url: "https://github.com/swiftlang/swift-subprocess.git",
- Getting Started: .upToNextMinor(from: "0.4.0")
- Getting Started: Then add the Subprocess module to your target dependencies:
- Getting Started: .product(name: "Subprocess", package: "swift-subprocess")
- Getting Started: Subprocess offers one package trait, SubprocessFoundation, which adds a dependency on Foundation and provides extensions on Foundation types like Data. This trait is enabled by default.

## Limitations and caveats

- Platform-Specific Options and Escape Hatches: PlatformOptions provides platform-specific settings for the subprocess:
- Platform-Specific Options and Escape Hatches: - **Unix:** userID, groupID, supplementaryGroups, processGroupID, createSession
- Platform-Specific Options and Escape Hatches: - **macOS:** All Unix options, plus qualityOfService and preSpawnProcessConfigurator
- Platform-Specific Options and Escape Hatches: - **Windows:** user credentials for starting the process as another user, console behavior, and window style
- Platform-Specific Options and Escape Hatches: On macOS, preSpawnProcessConfigurator provides direct access to the underlying posix_spawn attributes and file actions:
- Platform-Specific Options and Escape Hatches: var platformOptions = PlatformOptions()
- Platform-Specific Options and Escape Hatches: platformOptions.preSpawnProcessConfigurator = { spawnAttr, fileAttr in
- Platform-Specific Options and Escape Hatches: posix_spawnattr_getflags(&spawnAttr, &flags)

## Evidence and provenance

- README: https://github.com/swiftlang/swift-subprocess/blob/main/README.md
- README SHA: 101bd55f9d4abc80b042d3895e34859d1cb2aab9
- Manifests: CMakeLists.txt, Sources/CMakeLists.txt, cmake/modules/CMakeLists.txt, Sources/_SubprocessCShims/CMakeLists.txt, Sources/Subprocess/CMakeLists.txt
- Sampled source files: Package.swift, scripts/prep-linux-swift.sh, scripts/test-using-qemu.sh, Sources/_SubprocessCShims/include/process_shims.h
- Git tree state: captured
- Evidence fingerprint: 976fd0fc78fd9bcad0f08e1aa713fe3fbda743ca047f25988bb34d39764f7638

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
