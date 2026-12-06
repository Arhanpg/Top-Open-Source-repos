# google/GoogleSignIn-iOS

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/GoogleSignIn-iOS
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T09:48:45+00:00

## Project purpose

> [!IMPORTANT] > **CocoaPods distribution is deprecated.** CocoaPods trunk becomes read-only on December 2, 2026, and future Google Sign-In releases will be distributed through Swift Package Manager only. See Migrating from CocoaPods to Swift Package Manager.

## Why this project is used

Enables iOS and macOS apps to sign in with Google.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Bundler manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: GoogleSignIn/Sources/GIDAppCheck/Implementations/Fake/GIDAppCheckProviderFake.h, GoogleSignIn/Sources/GIDAppCheck/Implementations/Fake/GIDAppCheckProviderFake.m, GoogleSignIn/Sources/GIDAppCheck/Implementations/GIDAppCheck.h, GoogleSignIn/Sources/GIDAppCheck/Implementations/GIDAppCheck.m

## Setup and usage

- Installation: Google Sign-In is distributed with Swift Package Manager.
- Installation: In Xcode, choose **File > Add Package Dependencies…**, enter
- Installation: https://github.com/google/GoogleSignIn-iOS, and add the product you need to your target:
- Installation: * GoogleSignIn — the core SDK (Swift and Objective-C).
- Installation: * GoogleSignInSwift — the SwiftUI GoogleSignInButton.
- Installation: Or add it to your Package.swift:
- Installation: .package(url: "https://github.com/google/GoogleSignIn-iOS", from: "10.0.0")
- Installation: and depend on .product(name: "GoogleSignIn", package: "GoogleSignIn-iOS") (and, for SwiftUI,

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/GoogleSignIn-iOS/blob/main/README.md
- README SHA: 7f6d075b8336ccc7323b241831d8037d64442e2d
- Manifests: Gemfile
- Sampled source files: GoogleSignIn/Sources/GIDAppCheck/Implementations/Fake/GIDAppCheckProviderFake.h, GoogleSignIn/Sources/GIDAppCheck/Implementations/Fake/GIDAppCheckProviderFake.m, GoogleSignIn/Sources/GIDAppCheck/Implementations/GIDAppCheck.h, GoogleSignIn/Sources/GIDAppCheck/Implementations/GIDAppCheck.m
- Git tree state: captured
- Evidence fingerprint: 3760328778e63ed2ac683e87236bfcfb1896eda9cbf41e0d75a32e2229bbafc9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
