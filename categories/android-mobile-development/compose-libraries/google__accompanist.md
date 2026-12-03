---
repository: google/accompanist
url: https://github.com/google/accompanist
category: android-mobile-development
subcategory: compose-libraries
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, root Gradle build and Apache-2.0 LICENSE inspected
---

# google/accompanist

**GitHub:** [https://github.com/google/accompanist](https://github.com/google/accompanist)  
**Category:** Android and mobile development / Jetpack Compose supplementary libraries  
**Default branch:** `main`  
**Audit status:** Manual static review of the library catalogue, build configuration and migration/deprecation statements. No sample app or library module was built.

## Technology stack

- **Primary language/build:** Kotlin and Gradle in an AndroidX/Jetpack Compose-oriented multi-module project.
- **Main dependencies:** AndroidX Compose UI and related Android libraries; each Accompanist release is tied to specific Compose versions.
- **Modules:** README lists permissions, drawable painter and adaptive utilities among the libraries; the repository also retains modules and migration documentation for older APIs.
- **Publishing:** Gradle/Maven publishing configuration is present in the root build.
- **License:** Apache-2.0.

## Core features

- Provides supplementary libraries for Compose APIs or developer needs not yet available in the official toolkit.
- Includes Compose permissions, Android Drawable painters and adaptive layout utilities.
- Historically included navigation animation/material and system UI controller helpers.
- Serves as a “labs” environment for APIs that may later be moved into official AndroidX/Compose libraries.
- Includes release-specific Compose compatibility information and migration guidance.

## Why and how it is useful

Accompanist is useful for understanding or adopting supplementary Compose functionality where an official AndroidX API is not yet sufficient. It is also useful as historical reference material for APIs that have since moved into official libraries. For new development, compare each module with the recommended AndroidX replacement before adopting it.

## Evidence and verification status

- [Upstream README](https://github.com/google/accompanist/blob/main/README.md)
- [Root Gradle build](https://github.com/google/accompanist/blob/main/build.gradle)
- [LICENSE](https://github.com/google/accompanist/blob/main/LICENSE)
- Verified: purpose as a Compose “labs” group, named modules, release/Compose version guidance, migration notices and Apache-2.0 license.
- **Maintenance/API caveat:** README labels Navigation-Animation, Navigation-Material and System UI Controller as deprecated and removed, and points to built-in Compose Navigation/edge-to-edge alternatives. Do not start a new implementation with those removed modules.
- **Version compatibility caveat:** The README explicitly warns that Accompanist versions must match the Compose UI version because transitive dependencies can update Compose libraries. Use the release notes for the precise version pair.
- Not verified: compatibility of each retained module with every Compose release, Android runtime behavior, performance or production stability.
