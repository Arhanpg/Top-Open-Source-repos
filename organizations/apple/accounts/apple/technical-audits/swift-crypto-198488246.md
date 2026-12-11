# apple/swift-crypto

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/swift-crypto
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-11T11:18:04+00:00

## Project purpose

Swift Crypto is an open-source implementation of a substantial portion of the API of Apple CryptoKit suitable for use on Linux and ARM64 Windows platforms. It enables cross-platform or server applications with the advantages of CryptoKit.

## Why this project is used

Open-source implementation of a substantial portion of the API of Apple CryptoKit suitable for use on all Swift supported platforms.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Assembly, C++, C, Swift, NASL, Python, Shell, CMake
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Benchmarks/Benchmarks/Benchmarks.swift, Benchmarks/Package.swift, Package.swift, scripts/build-asm.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: If you believe you have identified a vulnerability in Swift Crypto, please report that vulnerability to Apple through the usual channel.
- Compatibility: Swift Crypto follows SemVer 2.0.0. Our public API is the same as that of CryptoKit (except where we lack an implementation entirely), as well as everything in the Server and Staging namespaces. Any symbol beginning with an underscore, and any product beginning with an underscore, is not subject to semantic versioning: these APIs may change without 
- Compatibility: What this means for you is that you should depend on Swift Crypto with a version range that covers everything from the minimum Swift Crypto version you require up to the next major version.
- Compatibility: In SwiftPM that can be easily done specifying for example from: "1.0.0" meaning that you support Swift Crypto in every version starting from 1.0.0 up to (excluding) 2.0.0.
- Compatibility: SemVer and Swift Crypto's Public API guarantees should result in a working program without having to worry about testing every single version for compatibility.
- Compatibility: Swift Crypto 2.0.0 was released in September 2021. The only breaking change between Swift Crypto 2.0.0 and 1.0.0 was the addition of new cases in the CryptoError enumeration. For most users, then, it's safe to depend on either the 1.0.0 _or_ 2.0.0 series of releases.
- Compatibility: Swift Crypto 3.0.0 was released in September 2023. Again the only breaking change was the addition of new cases in the CryptoError enumeration, so most users can safely depend on the 1.0.0, 2.0.0, or 3.0.0 series of releases.
- Compatibility: Swift Crypto 4.0.0 was released in September 2025. Again the only breaking change was the addition of new cases in the CryptoError enumeration, so most users can safely depend on the 1.0.0, 2.0.0, 3.0.0, or 4.0.0 series of releases. Note that in this release _CryptoExtras was renamed to CryptoExtras. The old products and targets have been kept arou

## Evidence and provenance

- README: https://github.com/apple/swift-crypto/blob/main/README.md
- README SHA: ea015a0c6b8756c4d478d031bdcd50891dad1662
- Manifests: CMakeLists.txt, Sources/CMakeLists.txt, cmake/modules/CMakeLists.txt, Sources/CCryptoBoringSSL/CMakeLists.txt, Sources/Crypto/CMakeLists.txt, Sources/CryptoBoringWrapper/CMakeLists.txt
- Sampled source files: Benchmarks/Benchmarks/Benchmarks.swift, Benchmarks/Package.swift, Package.swift, scripts/build-asm.py
- Git tree state: captured
- Evidence fingerprint: d6864dfab2e5d807d65532696e34ef01ca8b7ff5cb6f0fcffb2cfcc736bc6d50

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
