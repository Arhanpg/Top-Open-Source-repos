---
repository: chrisbanes/tivi
url: https://github.com/chrisbanes/tivi
category: android-mobile-development
subcategory: sample-applications
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
upstream_status: archived_deprecated
verification_scope: README, Gradle version catalog and Apache-2.0 LICENSE inspected
---

# chrisbanes/tivi

**GitHub:** [https://github.com/chrisbanes/tivi](https://github.com/chrisbanes/tivi)  
**Category:** Android and mobile development / Kotlin Multiplatform sample application  
**Default branch:** `main`  
**Repository status:** GitHub marks the repository archived. The maintainer's README explicitly says Tivi is deprecated/complete as of 12 November 2024.  
**Audit status:** Manual static review of the app architecture, platform setup and license. No Android/iOS/Desktop build was run.

## Technology stack

- **Language/framework:** Kotlin Multiplatform and Compose Multiplatform.
- **Targets:** Android, iOS and Desktop JVM are described in the README.
- **Architecture:** Multi-module project separating app, shared, core, data, domain, UI and task areas.
- **Libraries:** README/version catalog include Coroutines, SQLDelight, Ktor, OkHttp, Coil, Circuit, Kotlin Inject, Moko permissions, Firebase and related Compose Multiplatform tooling.
- **Build:** Gradle Kotlin DSL; iOS project uses Xcode and CocoaPods according to the README.
- **License:** Apache-2.0.

## Core features

- TV-show tracking application connected to Trakt.tv.
- Began as an Android app and later moved to Kotlin Multiplatform/Compose Multiplatform to share substantial code across platforms.
- Includes Android, iOS and Desktop JVM application targets.
- Provides an example of shared UI, data/domain boundaries and multiplatform dependency integration.
- README explains the required Trakt.tv and TMDb API/client keys for a working development setup.

## Why and how it is useful

Tivi remains a useful historical codebase for studying Kotlin Multiplatform and Compose Multiplatform architecture in a multi-platform application. It should be treated as a learning/reference project, not as a currently maintained starter app or production dependency.

## Evidence and verification status

- [Upstream README](https://github.com/chrisbanes/tivi/blob/main/README.md)
- [Gradle version catalog](https://github.com/chrisbanes/tivi/blob/main/gradle/libs.versions.toml)
- [LICENSE](https://github.com/chrisbanes/tivi/blob/main/LICENSE)
- Verified: maintainer's deprecation statement and date, GitHub archive status, platform targets, technology list and Apache-2.0 license.
- **Maintenance caveat:** The README says development was concluded after the 1.0.0 release on 12 November 2024; the maintainer also says the Play Store developer account was restricted and the iOS listing was removed. Treat current binaries/listings as historical unless verified independently.
- **Credential caveat:** Development setup requires Trakt.tv and TMDb API/client keys; the README links to their developer documentation.
- Not verified: current service API compatibility, reproducible build, app-store availability, security or runtime behavior on current Android/iOS versions.
