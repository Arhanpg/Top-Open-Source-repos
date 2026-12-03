---
repository: zacsweers/catchup
url: https://github.com/zacsweers/catchup
category: android-mobile-development
subcategory: sample-applications
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Gradle settings/version catalog and Apache-2.0 LICENSE.txt inspected
---

# zacsweers/catchup

**GitHub:** [https://github.com/zacsweers/catchup](https://github.com/zacsweers/catchup)  
**Category:** Android and mobile development / Kotlin sample application  
**Default branch:** `main`  
**Audit status:** Manual static review of the application's service aggregation model, Kotlin/Compose stack, build metadata and license. No app build or third-party API integration was run.

## Technology stack

- **Language/framework:** Kotlin, AndroidX/Jetpack and Compose Multiplatform components.
- **Architecture/DI:** README describes a Dagger-powered service/plugin architecture using Metro.
- **Data/storage:** SQLDelight and service-specific API integrations.
- **Networking:** Apollo GraphQL, Okio, OkHttp, Retrofit and Moshi are listed in the README.
- **Other libraries:** Coroutines, Firebase, Coil, KSP and developer/debug tooling such as LeakCanary.
- **Build:** Gradle Kotlin DSL. The inspected version catalog declares JDK 25, Kotlin 2.5.0 and multiple recent AndroidX/Compose dependency snapshots.
- **License:** Apache-2.0.

## Core features

- Aggregates short-form “front page” summaries from services such as Hacker News, Reddit, Medium, Product Hunt, Slashdot, Designer News, Dribbble and GitHub.
- Offers infinite scrolling for supported services, a unified UI, night mode and deep links into dedicated apps.
- README explicitly says it is not a full client for each service: it does not provide login or feed customization/filtering.
- Uses separate service implementations, making the repository useful for studying API quirks and multi-service integration.
- Some services require API keys; the README links to a wiki page describing which ones.

## Why and how it is useful

CatchUp is useful as an Android/Kotlin architecture example for aggregating multiple external content services into one concise interface. Its service/plugin design, local data layer and mixture of GraphQL/REST integrations can be studied separately from the user-facing app. The README also frames the project as a personal testing ground for architecture, libraries and API behavior.

## Evidence and verification status

- [Upstream README](https://github.com/ZacSweers/CatchUp/blob/main/README.md)
- [Gradle settings](https://github.com/ZacSweers/CatchUp/blob/main/settings.gradle.kts)
- [Gradle version catalog](https://github.com/ZacSweers/CatchUp/blob/main/gradle/libs.versions.toml)
- [LICENSE.txt](https://github.com/ZacSweers/CatchUp/blob/main/LICENSE.txt)
- Verified: supported service list, limitations stated by the README, Kotlin/Android/Compose technology descriptions, version catalog and Apache-2.0 license.
- **API/credential caveat:** Some content sources require API keys and upstream service APIs/rate limits can change. Check the linked wiki and current provider documentation before running the app.
- **Toolchain caveat:** The inspected version catalog lists a recent JDK/Kotlin/AGP/Compose toolchain, which may require newer Android Studio/Gradle installations than older setup guides.
- Not verified: current API availability, service-by-service correctness, build success, login (explicitly unsupported), performance or production readiness.
