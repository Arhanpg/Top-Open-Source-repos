# google/android-auto-companion-android

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/android-auto-companion-android
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:33:02+00:00

## Project purpose

Library that will abstract away the process of associating a phone with an Android Auto head unit. Once associated, a device will gain the ability to unlock the head unit via BLE. The library supports both iOS and Android, the code for which is contained with the ios and android directories respectively.

## Why this project is used

Library that will abstract away the process of associating a phone with an Android Auto head unit. Once associated, a device will gain the ability to unlock the head unit via BLE. The library supports both iOS and Android, the code for which is contained with the ios and android directories respectively.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Kotlin, Java
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: calendarsync/src/com/google/android/connecteddevice/calendarsync/android/AttendeeContentDelegate.java, calendarsync/src/com/google/android/connecteddevice/calendarsync/android/BaseContentDelegate.java, calendarsync/src/com/google/android/connecteddevice/calendarsync/android/CalendarContentDelegate.java, calendarsync/src/com/google/android/connecteddevice/calendarsync/android/CalendarSyncAccess.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/android-auto-companion-android/blob/main/README.md
- README SHA: 53f1a83e5b2d37733031e3da0a60427c5fac1eb4
- Manifests: build.gradle, calendarsync/build.gradle, communication/build.gradle, communicationproto/build.gradle, companionprotos/build.gradle, connectionservice/build.gradle
- Sampled source files: calendarsync/src/com/google/android/connecteddevice/calendarsync/android/AttendeeContentDelegate.java, calendarsync/src/com/google/android/connecteddevice/calendarsync/android/BaseContentDelegate.java, calendarsync/src/com/google/android/connecteddevice/calendarsync/android/CalendarContentDelegate.java, calendarsync/src/com/google/android/connecteddevice/calendarsync/android/CalendarSyncAccess.java
- Git tree state: captured
- Evidence fingerprint: 50f2ffcda63945d3be4955e88862dba34579f8ce2760a3778ba9f47daeb0244e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
