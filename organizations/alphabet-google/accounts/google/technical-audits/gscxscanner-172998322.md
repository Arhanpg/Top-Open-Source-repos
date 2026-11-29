# google/GSCXScanner

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/GSCXScanner
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-29T14:43:00+00:00

## Project purpose

Google Scanner for A11y abbreviated GSCX is a developer assistant, as an objective-C library it sits in an iOS app's process scanning it for issues to catch them before the developer even writes a test for them. The scanner comes built-in with checks for catching accessibility issues and supports an extensible plugin framework for adding your own checks.

## Why this project is used

iOS Accessibility Scanner

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Objective-C, Ruby
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Sources/GSCXActivitySourceMonitoring.h, Sources/GSCXAdjustableAccessibilityElement.h, Sources/GSCXAdjustableAccessibilityElement.m, Sources/GSCXAnalytics.h

## Setup and usage

- Getting Started: To install the scanner into your app create a copy of your app target and
- Getting Started: add GSCXScanner library as a dependency to it.
- Getting Started: Launch this new app target and your will notice a "Perform Scan" button overlaid
- Getting Started: on top of the app. Tap it and Scanner will scan you app and tell you if any
- Getting Started: **WARNING** You must not add this dependency directly to you app target but
- Getting Started: only to a copy of it so as to ensure you never ship your app with accessibility
- Getting Started: scanner installed on it.
- Getting Started: One additional step needed will be to provide GTXiLib

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/GSCXScanner/blob/master/README.md
- README SHA: f2c891dea4314d826c53563d1d83ddd7c2c3ecc0
- Manifests: none
- Sampled source files: Sources/GSCXActivitySourceMonitoring.h, Sources/GSCXAdjustableAccessibilityElement.h, Sources/GSCXAdjustableAccessibilityElement.m, Sources/GSCXAnalytics.h
- Git tree state: captured
- Evidence fingerprint: 35c3d3783dcddb43d40b465b3fc691e548f09115f049d562ef40e9e1ce66e6da

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
