# google/android-security-lints

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/android-security-lints
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:49:32+00:00

## Project purpose

This repository contains custom lint checks for Android development. These lint checks are by nature more security-focused and experimental than the built-in lint checks within Android Studio, and are intended for more security-conscious developers.

## Why this project is used

Custom security-focused lint checks for Android development

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Kotlin
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app/src/main/java/com/android/example/FakeFileProvider.kt, app/src/main/java/com/android/example/MainActivity.kt, checks/src/main/java/com/example/lint/checks/BadCryptographyUsageDetector.kt, checks/src/main/java/com/example/lint/checks/BluetoothAdapterDetector.kt

## Setup and usage

No setup information established.

## Limitations and caveats

- Android Security Lints: This repository contains custom lint checks for Android development. These lint
- Android Security Lints: checks are by nature more security-focused and experimental than the built-in
- Android Security Lints: lint checks within Android Studio, and are intended for more security-conscious
- Android Security Lints: These lint checks are based on guidance from the
- Android Security Lints: Android Application Security Knowledge Base
- Android Security Lints: that the Android Vulnerability Research team has developed, and common recurring
- Android Security Lints: vulnerabilities that the team spots in the wild.
- Android Security Lints: Android Lint Github Repo

## Evidence and provenance

- README: https://github.com/google/android-security-lints/blob/main/README.md
- README SHA: 4e463c7d55c9fdcd791d27bc9d524034ca6950d2
- Manifests: build.gradle, app/build.gradle, checks/build.gradle
- Sampled source files: app/src/main/java/com/android/example/FakeFileProvider.kt, app/src/main/java/com/android/example/MainActivity.kt, checks/src/main/java/com/example/lint/checks/BadCryptographyUsageDetector.kt, checks/src/main/java/com/example/lint/checks/BluetoothAdapterDetector.kt
- Git tree state: captured
- Evidence fingerprint: 7434981c38badda195295ab9d4dfe8d2f402c4891bec7a9a76e67391fbdbc74b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
