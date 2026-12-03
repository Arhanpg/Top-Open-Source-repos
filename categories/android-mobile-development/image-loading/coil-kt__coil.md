---
repository: coil-kt/coil
url: https://github.com/coil-kt/coil
category: android-mobile-development
subcategory: image-loading
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Gradle version catalog and Apache-2.0 LICENSE inspected
---

# coil-kt/coil

**GitHub:** [https://github.com/coil-kt/coil](https://github.com/coil-kt/coil)  
**Category:** Android and mobile development / image loading  
**Default branch:** `main`  
**Audit status:** Manual static review of the image-loading API, module structure, dependency versions and license. No Android or multiplatform sample was built.

## Technology stack

- **Language/ecosystem:** Kotlin, Coroutines and Okio; Android and Compose Multiplatform support.
- **Compose API:** `coil-compose` provides the `AsyncImage` composable.
- **Networking:** Pluggable network modules include OkHttp and Ktor integrations.
- **Modules:** Core, Compose, GIF, SVG, video, network clients, caching and testing modules are present.
- **Build:** Gradle Kotlin DSL with a version catalog. The inspected catalog pins Kotlin 2.5.0 and Compose Multiplatform 1.13.0 for that source snapshot.
- **License:** Apache-2.0.

## Core features

- Loads remote and local images for Android and Compose Multiplatform applications.
- Provides memory/disk caching, downsampling and request cancellation/pause behavior.
- Uses Kotlin-first APIs and Compose integration with `AsyncImage`.
- Supports optional format and media capabilities through GIF, SVG and video modules.
- Allows applications to select a networking implementation such as OkHttp or Ktor.
- Includes test and benchmarking modules in the repository.

## Why and how it is useful

Coil is useful for displaying images in native Android and Compose applications without implementing request lifecycle, caching and decoding logic in each screen. Its modular network and media support lets an app select the functionality it needs, while the Compose API fits naturally into declarative UI.

## Evidence and verification status

- [Upstream README](https://github.com/coil-kt/coil/blob/main/README.md)
- [Gradle version catalog](https://github.com/coil-kt/coil/blob/main/gradle/libs.versions.toml)
- [LICENSE](https://github.com/coil-kt/coil/blob/main/LICENSE.txt)
- Verified: stated Android/Compose Multiplatform scope, caching/cancellation features, published dependency examples, module layout, current version-catalog snapshot and Apache-2.0 license.
- **Dependency caveat:** README's quick-start example uses Coil 3.6.3 and requires selecting a networking module. Keep the core/Compose/network module versions aligned.
- Not verified: image-decoding correctness across every format, network error behavior, cache efficiency, memory performance or compatibility with a specific Android toolchain.
