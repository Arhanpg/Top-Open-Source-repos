---
repository: skydoves/balloon
url: https://github.com/skydoves/balloon
category: android-mobile-development
subcategory: ui-components
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Gradle version catalog and Apache-2.0 LICENSE inspected
---

# skydoves/balloon

**GitHub:** [https://github.com/skydoves/balloon](https://github.com/skydoves/balloon)  
**Category:** Android and mobile development / Compose tooltip and popup UI  
**Default branch:** `main`  
**Audit status:** Manual static review of the Compose Multiplatform rewrite, supported targets, build configuration and license. No sample app or platform target was built.

## Technology stack

- **Language/framework:** Kotlin and Compose Multiplatform.
- **Targets:** README lists Android, iOS, Desktop JVM and Web/WASM support for the 2.x line.
- **UI:** Custom tooltips/popups with arrows, animations and Compose-drawn content.
- **Build:** Gradle Kotlin DSL; the inspected version catalog declares Kotlin 2.4.10 and Compose Multiplatform 1.10.3 for that source snapshot.
- **License:** Apache-2.0.

## Core features

- Provides fully customizable tooltip/popup components for Compose.
- Supports arrows, configurable placement and animation.
- The 2.0 rewrite removes the former Android `PopupWindow`/View-based API in favor of Compose rendering.
- Supports Android, iOS, Desktop and Web/WASM targets as described by the README.
- Retains documentation for the earlier 1.x View-based implementation at version 1.7.6.
- Provides examples, samples and benchmark modules.

## Why and how it is useful

Balloon is useful when an app needs contextual tooltips or anchored popup UI with more customization than a basic tooltip. The 2.x Compose Multiplatform version is relevant for shared UI across targets; the older 1.x branch/documentation remains useful for Android View-based applications that have not migrated to Compose.

## Evidence and verification status

- [Upstream README](https://github.com/skydoves/balloon/blob/main/README.md)
- [Gradle version catalog](https://github.com/skydoves/balloon/blob/main/gradle/libs.versions.toml)
- [LICENSE](https://github.com/skydoves/balloon/blob/main/LICENSE)
- Verified: 2.0 Compose Multiplatform rewrite, supported-target claims, 1.x legacy version reference, version catalog and Apache-2.0 license.
- **Migration caveat:** The 2.x API is a full rewrite. Existing 1.x View-based integrations should follow the migration guide or remain pinned to the documented 1.x line rather than assuming drop-in compatibility.
- **Compatibility caveat:** Compose Multiplatform target support and Kotlin/Compose versions need to match the selected published artifact and target platform.
- Not verified: rendering parity across platforms, accessibility, tooltip placement behavior, performance, or production stability.
