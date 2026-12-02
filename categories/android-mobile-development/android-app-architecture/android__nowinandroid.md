---
repository: android/nowinandroid
url: https://github.com/android/nowinandroid
category: android-mobile-development
subcategory: android-app-architecture
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P2 / T3 / E1 / Actively developed.
---

# android/nowinandroid

**GitHub:** [https://github.com/android/nowinandroid](https://github.com/android/nowinandroid)  
**Category:** android-mobile-development / android-app-architecture  
**Source-report category:** 9. Android and Mobile Development  
**Stars in report (2026-12-02):** 22,200  
**License in report:** Apache-2.0  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Google's official real-world Android application built 100% in Kotlin and Jetpack Compose demonstrating opinionated multi-module Clean Architecture, offline-first synchronization, and Material 3 adaptive design across phones, tablets, and foldables.

## Why it is useful

Widely treated as the canonical reference blueprint for modern Android modularization, Gradle convention plugins (build-logic), and strict module-boundary governance (feature:api vs feature:impl).

## Core features

Strict 2-part feature modularization (api navigation keys vs impl UI/ViewModels); automated Mermaid module dependency graphs updated via CI (graphUpdate); offline-first Room + Proto DataStore + WorkManager exponential-backoff sync; Material 3 design system catalog (app-nia-catalog); Macrobenchmark module (benchmarks/); custom Lint rules (lint/) and Hilt test harness.

## Technology stack

Kotlin, Jetpack Compose, Material 3, Coroutines & StateFlow, Hilt DI, Room, Proto DataStore, WorkManager, Retrofit, Gradle Convention Plugins (build-logic), AGP 9.0 (newDsl migration commit eee94e4), Spotless.

## Architecture

Three-tier module graph (app → feature:*:api|impl → core:* including data, designsystem, ui, network, common, testing) forbidding cross-feature impl dependencies; unidirectional data flow via collectAsStateWithLifecycle() verified directly in InterestsScreen.kt.

## Installation and quick start

Clone and open in latest stable Android Studio; select app run configuration with demoDebug or demoRelease build variant (since prod relies on a private Google backend).

## Practical use cases and integration

Direct architectural template for commercial Android apps, convention-plugin reuse, and Compose adaptive UI + testing study.

## Community and trend evidence

Live Play Store companion app; #1 listed architecture blueprint in awesome-mobile-interviews.

## License and security

Apache-2.0; open issues transparently track real edge cases (e.g., FLAG_SECURE on Pixel #2132, configuration cache breakage from OSS Licenses plugin #2031).

## Limitations and risks

Production backend server is not publicly available (demo variants only); active issues flag minor tech debt such as an SSOT TODO in InterestsScreen.kt (#2006) and a TODO() crash in TopicUiState.Error (#2108); raw libs.versions.toml not directly rendered.

## Engineering value score

9.09 / 10 (Usefulness: 9.3 | Popularity: P2 (C:9.4) | Trend: T3 (A:8.6) — U:9.3 P:9.0 I:8.2 Q:9.6 D:9.6 C:9.4 A:8.6 N:8.4 G:8.5 R:10.0).

## Evidence and audit status

Directly browsed GitHub repo, ModularizationLearningJourney.md, app/README.md, raw InterestsScreen.kt, and issues (github.com/android/nowinandroid). README, source code, and module graph verified; raw libs.versions.toml unavailable and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
