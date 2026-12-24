# google/bluesky-watchface

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/bluesky-watchface
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:10:58+00:00

## Project purpose

Blue Sky is a watchface that shows the Sun as an hour hand against the blue sky. Calendar events are displayed as buildings in a city's skyline around a 12 or 24 hour face. Shorter events resemble tall towers while longer events look more like wide warehouses. While Pebble's built in timeline feature makes it easy to find out more about these events, a companion app is required to get the same information into the watch face itself. Only Android is supported.

## Why this project is used

Blue Sky is a watchface that shows the Sun as an hour hand against the blue sky. Calendar events are displayed as buildings in a city's skyline around a 12 or 24 hour face. Shorter events resemble tall towers while longer events look more like wide warehouses. While Pebble's built in timeline feature makes it easy to find out more about these events, a companion app is required to get the same information into the watch face itself. Only Android is supported.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, Java, Objective-C, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: pebble/src/main.c, android/src/androidTest/java/ca/joshuatacoma/bluesky/MainActivityTest.java, android/src/main/java/ca/joshuatacoma/bluesky/BlueSkyConstants.java, android/src/main/java/ca/joshuatacoma/bluesky/CalendarBridge.java

## Setup and usage

- Installation: Since this app is not yet available in the [Pebble Appstore][], it can only be
- Installation: installed using developer tools.
- Installation: Install the watchface:
- Installation: 1. Install the [Pebble SDK][].
- Installation: 2. Learn how to tell the command line tools where your watch is: [Pebble
- Installation: 3. cd bluesky-watchface/pebble
- Installation: [Pebble Appstore]: https://apps.getpebble.com
- Installation: [Pebble SDK]: https://developer.getpebble.com/sdk

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/bluesky-watchface/blob/master/README.md
- README SHA: 6893a7f844b3a6979e999fafe103c8293f39ffda
- Manifests: android/build.gradle
- Sampled source files: pebble/src/main.c, android/src/androidTest/java/ca/joshuatacoma/bluesky/MainActivityTest.java, android/src/main/java/ca/joshuatacoma/bluesky/BlueSkyConstants.java, android/src/main/java/ca/joshuatacoma/bluesky/CalendarBridge.java
- Git tree state: captured
- Evidence fingerprint: 61170f8c7502b4d4b8e6b7aadd1bcba0f11319965e7741ac5669d495c16dd228

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
