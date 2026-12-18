# google/android-auto-companion-ios

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/android-auto-companion-ios
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T23:46:13+00:00

## Project purpose

Library that abstracts away the process of associating a phone with an Android Auto head unit. Once associated, a device will gain the ability to unlock the head unit via BLE.

## Why this project is used

Library that abstracts away the process of associating a phone with an Android Auto head unit. Once associated, a device will gain the ability to unlock the head unit via BLE.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Swift, Objective-C
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Binaries/AndroidAutoUKey2Wrapper.xcframework/ios-arm64/AndroidAutoUKey2Wrapper.framework/Headers/AAECryptoOps.h, Binaries/AndroidAutoUKey2Wrapper.xcframework/ios-arm64/AndroidAutoUKey2Wrapper.framework/Headers/AAEParseResult.h, Binaries/AndroidAutoUKey2Wrapper.xcframework/ios-arm64/AndroidAutoUKey2Wrapper.framework/Headers/AAEUKey2Wrapper.h, Binaries/AndroidAutoUKey2Wrapper.xcframework/ios-arm64/AndroidAutoUKey2Wrapper.framework/Headers/AndroidAutoUKey2Wrapper.h

## Setup and usage

- Usage: When the logger is initialized, the subsystem is inferred from the calling
- Usage: context, and the category is derived from the type and the subsystem.
- Usage: let log = Logger(for: DemoType.self)
- Usage: It follows the modifier pattern in which a log instance is immutable from
- Usage: the public API, and a modifier can configure and return a new log. The
- Usage: most common property that can be configured this way is the level.
- Usage: The log record may contain information to be redacted when persisted as such:
- Usage: log.info("Test for id:", redacting: "abc123")

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/android-auto-companion-ios/blob/main/README.md
- README SHA: a3bca2a205bdb6e6a464a48a6541c9c89c80063a
- Manifests: none
- Sampled source files: Binaries/AndroidAutoUKey2Wrapper.xcframework/ios-arm64/AndroidAutoUKey2Wrapper.framework/Headers/AAECryptoOps.h, Binaries/AndroidAutoUKey2Wrapper.xcframework/ios-arm64/AndroidAutoUKey2Wrapper.framework/Headers/AAEParseResult.h, Binaries/AndroidAutoUKey2Wrapper.xcframework/ios-arm64/AndroidAutoUKey2Wrapper.framework/Headers/AAEUKey2Wrapper.h, Binaries/AndroidAutoUKey2Wrapper.xcframework/ios-arm64/AndroidAutoUKey2Wrapper.framework/Headers/AndroidAutoUKey2Wrapper.h
- Git tree state: captured
- Evidence fingerprint: d6dda13fcceae6dab6ea4555a50d987dc76641fd4f65ed58889ddf6f62f9d3e4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
