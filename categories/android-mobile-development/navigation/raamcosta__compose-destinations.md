---
repository: raamcosta/compose-destinations
url: https://github.com/raamcosta/compose-destinations
category: android-mobile-development
subcategory: navigation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Gradle version catalog and Apache-2.0 LICENSE.txt inspected
---

# raamcosta/compose-destinations

**GitHub:** [https://github.com/raamcosta/compose-destinations](https://github.com/raamcosta/compose-destinations)  
**Category:** Android and mobile development / type-safe Compose navigation  
**Default branch:** `main`  
**Audit status:** Manual static review of the KSP/code-generation architecture, version catalog, migration guidance and license. No sample application or KSP task was run.

## Technology stack

- **Language/framework:** Kotlin and Jetpack Compose.
- **Code generation:** Kotlin Symbol Processing (KSP) generates destination and navigation code from annotations.
- **Underlying navigation:** Uses official Jetpack Compose Navigation rather than replacing it with a separate navigation runtime.
- **Build:** Gradle Kotlin DSL with Kotlin 2.2.20, KSP 2.2.20-2.0.2 and Compose 1.9.3 in the inspected version catalog.
- **Android compatibility:** Version catalog specifies min SDK 21, compile/target SDK 35 for the inspected source snapshot.
- **License:** Apache-2.0.

## Core features

- Generates type-safe navigation destinations from annotated Composable functions.
- Provides type-safe navigation arguments and result passing.
- Simplifies navigation graph construction and destination reuse.
- Supports deep links, bottom-sheet destinations, navigation animations and Wear OS.
- README recommends V2 for new users and provides a migration guide from V1.

## Why and how it is useful

Compose Destinations is useful for Android apps that use Compose Navigation but want generated, type-safe destination APIs and less navigation boilerplate. It keeps the underlying official Navigation components while using KSP to create strongly typed wrappers around screens and arguments.

## Evidence and verification status

- [Upstream README](https://github.com/raamcosta/compose-destinations/blob/main/README.md)
- [Gradle version catalog](https://github.com/raamcosta/compose-destinations/blob/main/gradle/libs.versions.toml)
- [LICENSE.txt](https://github.com/raamcosta/compose-destinations/blob/main/LICENSE.txt)
- Verified: V2 recommendation, KSP-based generation, major navigation features, SDK/toolchain declarations and Apache-2.0 license.
- **Migration caveat:** README describes V2 as the current major version and strongly recommends it for new apps. Legacy V1 examples may not match current APIs; use the V2 docs and migration guide.
- **Compatibility caveat:** Keep the Compose Destinations, Kotlin, KSP and Jetpack Navigation versions aligned according to the release documentation.
- Not verified: generated code correctness for a particular project, build success, deep-link behavior, saved-state/result edge cases or runtime performance.
