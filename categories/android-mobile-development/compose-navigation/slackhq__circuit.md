---
repository: slackhq/circuit
url: https://github.com/slackhq/circuit
category: android-mobile-development
subcategory: compose-navigation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P3 / T2 / E1 / Production-oriented.
---

# slackhq/circuit

**GitHub:** [https://github.com/slackhq/circuit](https://github.com/slackhq/circuit)  
**Category:** android-mobile-development / compose-navigation  
**Source-report category:** 9. Android and Mobile Development  
**Stars in report (2026-12-02):** 1,900  
**License in report:** Apache-2.0  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Lightweight, Compose-from-the-ground-up application architecture framework for Android and Kotlin Multiplatform (iOS, Desktop, JS) using the Compose Runtime for both UI rendering (Ui) and business-logic state machines (Presenter), keyed by type-safe Screen objects.

## Why it is useful

Removes Android ViewModel + XML/central-graph navigation boilerplate, runs in production at Slack, powers marquee KMP apps like Chris Banes' Tivi, and supports dynamic/nested screens cleanly without static central nav-graph sprawl.

## Core features

Strict Presenter / Ui decoupling via immutable UiState + eventSink; Compose Multiplatform first-party retain state preservation (circuit-retained); NavStack + SaveableBackStack + rememberAnsweringNavigator result delivery; @CircuitInject / @SubCircuitInject KSP codegen; circuit-overlay and circuit-shared-elements; kotlinx- serialization state saving (circuit-serialization-reflect); dedicated circuit-test harness.

## Technology stack

Kotlin 2.2.21, Compose Multiplatform 1.9.2 / Compose Runtime 1.11.4, KSP 2.2.20-2.0.4, Molecule 2.2.0, Dagger 2.60.1, Android compileSdk 37 / minSdk 23, kotlinx.serialization (all exact versions verified from CHANGELOG.md).

## Architecture

Modular 18-artifact Gradle build (circuit-runtime, circuit-foundation, circuit- retained, circuit-codegen, circuit-overlay, circuit-shared-elements, circuit-test, circuitx) wiring screens to presenter/UI factories via Circuit.Builder().

## Installation and quick start

Apply kotlin("plugin.serialization"), add implementation("com.slack.circuit:circuit-foundation:<ver>") and circuit-serialization- reflect, wrap root UI in CircuitCompositionLocals(circuit) with NavigableCircuitContent.

## Practical use cases and integration

Production Android + iOS + Desktop KMP apps, testable MVI/UDF screens without Android framework coupling, and Dagger/Anvil/Koin codegen injection.

## Community and trend evidence

Production-proven at Slack; featured in awesome- mobile-interviews and chrisbanes/tivi; tight issue hygiene (4 open issues).

## License and security

Apache-2.0 with dedicated SECURITY.md.

## Limitations and risks

Dropping default Android Parcelable supertypes on Screen/PopResult requires migrating legacy apps to kotlinx.serialization or ParcelableScreen; conceptual shift for teams accustomed to AAC ViewModel + Navigation Compose.

## Engineering value score

9.09 / 10 (Usefulness: 9.2 | Popularity: P3 (C:7.8) | Trend: T2 (A:9.2) — U:9.2 P:9.3 I:9.0 Q:9.5 D:9.3 C:7.8 A:9.2 N:9.0 G:9.0 R:9.4).

## Evidence and audit status

Directly browsed GitHub repo, CHANGELOG.md, official tutorial, and architecture discussions (github.com/slackhq/circuit, slackhq.github.io/circuit/). README, module tree, and CHANGELOG.md dependency versions verified; raw build.gradle.kts and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
