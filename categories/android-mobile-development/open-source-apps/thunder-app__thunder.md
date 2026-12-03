---
repository: thunder-app/thunder
url: https://github.com/thunder-app/thunder
category: android-mobile-development
subcategory: open-source-apps
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, pubspec.yaml and AGPL-3.0 LICENSE inspected
---

# thunder-app/thunder

**GitHub:** [https://github.com/thunder-app/thunder](https://github.com/thunder-app/thunder)  
**Category:** Android and mobile development / cross-platform social client  
**Default branch:** `develop`  
**Audit status:** Manual static review of the Flutter/Lemmy client, package manifest, maintenance notice and license. No iOS/Android build or Lemmy instance connection was run.

## Technology stack

- **Framework/runtime:** Flutter and Dart; the inspected `pubspec.yaml` declares Dart 3.14+ and Flutter 3.50.1+.
- **Platforms:** Android and iOS.
- **Architecture/state:** Flutter application using BLoC/Cubit patterns and related state-management packages.
- **Persistence/networking:** Drift/SQLite, HTTP, connectivity, image caching, deep links, media playback and other plugins listed in the package manifest.
- **Localization:** Flutter localization generation and multilingual strings.
- **License:** GNU Affero General Public License v3.0 (AGPL-3.0).

## Core features

- Open-source client for Lemmy communities on Android and iOS.
- Provides general/local/subscribed feeds, community and user views, searching and moderation controls.
- Supports instance information, posts/comments browsing and configurable gestures.
- README links to Google Play, Apple App Store, IzzyOnDroid and GitHub releases.
- Maintainer describes the application as a personal side project and explicitly labels development as active alpha, warning that significant breaking changes may occur.

## Why and how it is useful

Thunder is useful as a Flutter reference for a cross-platform social client with feed browsing, threaded discussions, local persistence, localization and media handling. It can also be studied as an example of integrating a third-party federated social platform into a mobile UI.

## Evidence and verification status

- [Upstream README](https://github.com/thunder-app/thunder/blob/develop/README.md)
- [Dart/Flutter package manifest](https://github.com/thunder-app/thunder/blob/develop/pubspec.yaml)
- [AGPL-3.0 LICENSE](https://github.com/thunder-app/thunder/blob/develop/LICENSE)
- Verified: application purpose, Flutter/Dart version requirements, dependency families, distribution links, stated alpha status and AGPL-3.0 license.
- **Maturity caveat:** The README explicitly says the app is in active alpha development and significant breaking changes may occur between versions. Pin a release/commit rather than assuming the development branch is stable.
- **License caveat:** AGPL-3.0 has source-offer obligations for modified versions used over a network; review its terms before distributing or operating modified versions.
- Not verified: current store release parity, iOS/Android build success, Lemmy server compatibility, security, performance or feature completeness.
