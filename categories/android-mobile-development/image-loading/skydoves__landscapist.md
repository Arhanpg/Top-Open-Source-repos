---
repository: skydoves/landscapist
url: https://github.com/skydoves/landscapist
category: android-mobile-development
subcategory: image-loading
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Gradle version catalog, root build and Apache-2.0 LICENSE inspected
---

# skydoves/landscapist

**GitHub:** [https://github.com/skydoves/landscapist](https://github.com/skydoves/landscapist)  
**Category:** Android and mobile development / pluggable Compose image loading  
**Default branch:** `main`  
**Audit status:** Manual static review of the image-loader abstraction, backend integrations, multiplatform build configuration and license. No image-loading benchmark or UI sample was run.

## Technology stack

- **Language/framework:** Kotlin, Jetpack Compose and Compose Multiplatform.
- **Image-loading backends:** Integrates with Coil, Glide and Fresco through pluggable modules.
- **Targets:** README describes Android and Kotlin Multiplatform support; root build includes Android, Compose Multiplatform and web/demo-related modules.
- **UI features:** Image state observation, custom composables, placeholders, transformations, crossfades and other animation plugins.
- **Build:** Gradle Kotlin DSL and a version catalog; the inspected source snapshot declares Kotlin 2.4.0, Compose Multiplatform 1.12.2 and related backend versions.
- **License:** Apache-2.0.

## Core features

- Provides a Compose-oriented abstraction for displaying remote images through selectable backend libraries.
- Supports Coil, Glide and Fresco integrations.
- Exposes image-loading state for custom UI and behavior.
- Includes composable placeholders, image transformations, animations, zoomable/gallery and SVG-related modules.
- Provides a browser playground; README describes a WebAssembly build for experimenting with image options and plugins.
- Includes benchmark and demo projects in the repository.

## Why and how it is useful

Landscapist is useful when an Android/Compose project wants a declarative image component but needs flexibility to select or switch the underlying image-loading engine. Its state and plugin APIs can help build custom loading/error UI and transitions. It is an abstraction layer rather than a replacement for understanding the selected backend's cache, networking and decoding behavior.

## Evidence and verification status

- [Upstream README](https://github.com/skydoves/landscapist/blob/main/README.md)
- [Gradle version catalog](https://github.com/skydoves/landscapist/blob/main/gradle/libs.versions.toml)
- [Root Gradle build](https://github.com/skydoves/landscapist/blob/main/build.gradle.kts)
- [LICENSE](https://github.com/skydoves/landscapist/blob/main/LICENSE)
- Verified: backend integrations, plugin model, Compose/KMP positioning, source module layout, version catalog and Apache-2.0 license.
- **Compatibility caveat:** The selected backend (Coil/Glide/Fresco) and Landscapist modules have independent version requirements. Follow the version catalog and the release-specific documentation rather than mixing arbitrary major versions.
- **Performance caveat:** The README makes performance/recomposition claims and reports monthly download counts; this audit did not independently benchmark or reproduce those figures.
- Not verified: image cache behavior, recomposition metrics, backend parity, web/WASM runtime, memory usage or production stability.
