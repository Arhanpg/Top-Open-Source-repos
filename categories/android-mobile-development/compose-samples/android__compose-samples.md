---
repository: android/compose-samples
url: https://github.com/android/compose-samples
category: android-mobile-development
subcategory: compose-samples
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Apache-2.0 LICENSE and top-level sample-project layout inspected
---

# android/compose-samples

**GitHub:** [https://github.com/android/compose-samples](https://github.com/android/compose-samples)  
**Category:** Android and mobile development / official Jetpack Compose sample projects  
**Default branch:** `main`  
**Audit status:** Manual static review of the sample index and repository layout. Individual sample projects were not built or run.

## Technology stack

- **Language/framework:** Kotlin and Jetpack Compose for Android.
- **Build environment:** Multiple independent Android Studio/Gradle projects in one repository.
- **Sample areas:** Material theming, UI state, navigation, animations, local persistence, image loading, adaptive layouts and testing.
- **License:** Apache-2.0.

## Core features

- Provides individual Android Studio projects for learning Compose at different complexity levels.
- Named examples in the README include JetNews, Jetchat, Jetsnack, Jetcaster, Reply and JetLagged.
- Demonstrates real-world architecture, Material 3, dynamic color, dark/light themes, resource loading, Room, Coroutines, adaptive layouts and UI testing.
- Includes additional sample links such as Now in Android, allowing learners to move from small examples to broader application codebases.

## Why and how it is useful

This repository is useful as an official-source learning reference for Compose patterns. Rather than providing one application or a packaged component library, it contains several independent projects that can be opened and studied separately. It is particularly useful for comparing implementation approaches at different levels of complexity.

## Evidence and verification status

- [Upstream README](https://github.com/android/compose-samples/blob/main/README.md)
- [LICENSE](https://github.com/android/compose-samples/blob/main/LICENSE)
- Verified: project-per-sample structure, named examples, README feature descriptions and Apache-2.0 license.
- **Build caveat:** The README requires Android Studio; samples can have separate dependency/toolchain requirements. Select one project and follow its own Gradle configuration rather than assuming all samples share an identical setup.
- **Version caveat:** Samples evolve independently. Verify the Compose, Android Gradle Plugin, Kotlin and SDK versions in the selected sample before integrating code into an application.
- Not verified: build success, runtime behavior, feature parity, benchmark results or compatibility of every sample with a current Android Studio installation.
