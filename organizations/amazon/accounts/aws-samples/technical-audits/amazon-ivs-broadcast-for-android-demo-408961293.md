# aws-samples/amazon-ivs-broadcast-for-android-demo

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-ivs-broadcast-for-android-demo
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:45:12+00:00

## Project purpose

This repository contains a demo app, which shows how to use the Amazon IVS mobile broadcasting SDK to create a mobile streaming app on Android using Kotlin.

## Why this project is used

This repository contains a broadcasting application for Android. The app is built on Amazon IVS and uses the Amazon IVS Broadcast SDK to stream video from an Android device to an Amazon IVS channel.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Kotlin
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle Kotlin build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app/src/main/java/com/amazon/ivs/broadcast/App.kt, app/src/main/java/com/amazon/ivs/broadcast/cache/PreferenceProvider.kt, app/src/main/java/com/amazon/ivs/broadcast/common/broadcast/BroadcastExtensions.kt, app/src/main/java/com/amazon/ivs/broadcast/common/broadcast/BroadcastManager.kt

## Setup and usage

No setup information established.

## Limitations and caveats

- Known Issues: - The app is currently locked to portrait orientation because of a potential issue on some devices. A fix is being investigated.
- Known Issues: - Screen sharing more than once during a broadcast session can lead to app instability and unexpected behavior. A fix for this issue is being investigated.
- Known Issues: - This app has only been tested on devices running API level 29 or later. While this app may work on devices running older versions of Android, it has not been tested on them.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-ivs-broadcast-for-android-demo/blob/main/README.md
- README SHA: ea03ce68038adbf898284b73f4bef86bb1095408
- Manifests: build.gradle.kts, app/build.gradle.kts
- Sampled source files: app/src/main/java/com/amazon/ivs/broadcast/App.kt, app/src/main/java/com/amazon/ivs/broadcast/cache/PreferenceProvider.kt, app/src/main/java/com/amazon/ivs/broadcast/common/broadcast/BroadcastExtensions.kt, app/src/main/java/com/amazon/ivs/broadcast/common/broadcast/BroadcastManager.kt
- Git tree state: captured
- Evidence fingerprint: 60243bcb072502a1da5c2fc74936d14959ca73ddf3521ec4a56e93c497b4766e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
