---
repository: arrow-kt/arrow
url: https://github.com/arrow-kt/arrow
category: android-mobile-development
subcategory: functional-programming
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Gradle properties/build and bundled license notices inspected
---

# arrow-kt/arrow

**GitHub:** [https://github.com/arrow-kt/arrow](https://github.com/arrow-kt/arrow)  
**Category:** Android and mobile development / functional programming for Kotlin  
**Default branch:** `main`  
**Audit status:** Manual static review of the library purpose, Gradle multi-module structure and license notices. No Kotlin Multiplatform sample or functional program was built.

## Technology stack

- **Language/ecosystem:** Kotlin and Kotlin Multiplatform.
- **Build:** Gradle Kotlin DSL with a multi-module project under `arrow-libs/`.
- **Libraries/concepts:** Functional data types such as `Option` and `Either`, typed errors, functional operators, immutable data structures, coroutines/resources and resilience abstractions.
- **Publishing:** Gradle properties configure Maven Central/Sonatype publishing and release signing.
- **License:** Apache-2.0 for Arrow's main code, with additional third-party license notices bundled in the root LICENSE.

## Core features

- Provides typed functional-programming abstractions and data types for Kotlin applications and libraries.
- Supports typed error handling and functional control-flow constructs.
- Includes collection/function utilities, immutable data, coroutines/resource handling and resilience modules.
- Aims to provide shared abstractions that can be reused across Kotlin libraries.
- Has multiple modules for core, optics, coroutines, resilience, serialization and framework integrations.

## Why and how it is useful

Arrow is useful for Kotlin teams that want to introduce functional programming patterns without building common abstractions themselves. Its typed error handling and composable functional APIs can improve explicitness around failure and resource management. It is a general Kotlin library rather than an Android-only toolkit.

## Evidence and verification status

- [Upstream README](https://github.com/arrow-kt/arrow/blob/main/README.md)
- [Gradle properties](https://github.com/arrow-kt/arrow/blob/main/gradle.properties)
- [Root Gradle build](https://github.com/arrow-kt/arrow/blob/main/build.gradle.kts)
- [LICENSE and third-party notices](https://github.com/arrow-kt/arrow/blob/main/LICENSE)
- Verified: functional-programming role, listed data types/capabilities, Gradle multi-module configuration, publishing setup and Apache-2.0 primary license.
- **License caveat:** The root license file also reproduces notices for code derived from Cats (MIT) and Scalaz (BSD-style). Preserve all applicable notices when redistributing relevant code.
- **Version caveat:** README badges and the source branch's build version may not represent the same release snapshot. Use the published artifact version and matching documentation when integrating Arrow.
- Not verified: compiler compatibility for a specific app, runtime behavior, performance or module-by-module third-party provenance.
