---
repository: androiddevnotes/awesome-jetpack-compose-android-apps
url: https://github.com/androiddevnotes/awesome-jetpack-compose-android-apps
category: android-mobile-development
subcategory: compose-app-catalogues
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README and root file inventory inspected
---

# androiddevnotes/awesome-jetpack-compose-android-apps

**GitHub:** [https://github.com/androiddevnotes/awesome-jetpack-compose-android-apps](https://github.com/androiddevnotes/awesome-jetpack-compose-android-apps)  
**Category:** Android and mobile development / Jetpack Compose app catalogue  
**Default branch:** `master`  
**Audit status:** Manual static review of the curated list and its taxonomy. This is a discovery catalogue, not an Android library or sample application; linked projects were not individually audited.

## Technology stack

- **Project type:** Markdown “Awesome” list of Android applications built with Jetpack Compose.
- **Content format:** Curated repository links, short project descriptions and stated technology-stack notes.
- **Taxonomy:** Groups projects by architecture/pattern (including MVVM and MVI) and by libraries/technologies used.
- **Runtime/build system:** No application runtime, root Gradle build or dependency manifest was present in the inspected root listing.
- **License:** No root LICENSE file was present in the inspected root listing; reuse permissions are not established by the files reviewed.

## Core features

- Collects open-source Android apps that use Jetpack Compose.
- Provides examples across architecture styles and common Android libraries such as Hilt, Coroutines/Flow, Retrofit, Room, Paging, Navigation and Coil, as stated by individual catalogue entries.
- Helps developers discover codebases that can be studied for UI patterns, app architecture and library integration.
- README badge reports 58 applications in the inspected snapshot; this is a catalogue-maintainer count and may change.

## Why and how it is useful

This repository is useful as a starting point for finding real Android applications that use Compose rather than relying only on isolated component demos. Developers can follow the linked projects to study how UI, navigation, persistence, networking and state management are combined in larger apps.

## Evidence and verification status

- [Upstream README](https://github.com/androiddevnotes/awesome-jetpack-compose-android-apps/blob/master/README.md)
- Verified: catalogue purpose, MVVM/MVI grouping, examples of technology annotations and the README's 58-app count.
- **Freshness caveat:** The count and entries are a snapshot of the README. Check each upstream repository's latest commit, build configuration and Compose version before copying an implementation.
- **License caveat:** No root LICENSE was found in the inspected listing. The catalogue does not establish the licensing of the projects it links to; check each linked repository independently.
- Not verified: completeness of the catalogue, status or compatibility of all 58 listed apps, accuracy of every stack annotation or permission to redistribute linked code.
