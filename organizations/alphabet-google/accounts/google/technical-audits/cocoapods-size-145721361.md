# google/cocoapods-size

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/cocoapods-size
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:38:27+00:00

## Project purpose

According to this article, the number one reason users uninstall apps is the size. Having a large app can significantly reduce adoption and retention (at the time of writing, apps over 150MB cannot be downloaded over a cellular network). As an SDK developer, it is even more critical to keep your library size in check, as app developers will refuse using your SDK if it adds too much bloat to their app.

## Why this project is used

Measure the final binary size for the given set of Cocoapods.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Swift, Objective-C
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: measure_cocoapod_size.py, sizetestproject/SizeTest/AppDelegate.h, sizetestproject/SizeTest/AppDelegate.m, sizetestproject/SizeTest/main.m

## Setup and usage

- Usage examples: Measuring the size of the CocoaPod named AFNetworking using the latest released version:
- Usage examples: ./measure_cocoapod_size.py --cocoapods AFNetworking
- Usage examples: Size comes out to be 231568 bytes (measured at version 3.2.1)
- Usage examples: Measuring the size of the AFNetworking CocoaPod at version 3.2.0:
- Usage examples: ./measure_cocoapod_size.py --cocoapods AFNetworking:3.2.0
- Usage examples: Size comes out to be 231544 bytes
- Usage examples: Measuring the size of the FirebaseMessaging CocoaPod at version 3.0.2 with FirebaseAnalytics at version 5.0.0:
- Usage examples: ./measure_cocoapod_size.py --cocoapods FirebaseMessaging:3.0.2 FirebaseAnalytics:5.0.0

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/cocoapods-size/blob/master/README.md
- README SHA: dd639634313b287fcca2dd41487f9b6a1dc67c63
- Manifests: none
- Sampled source files: measure_cocoapod_size.py, sizetestproject/SizeTest/AppDelegate.h, sizetestproject/SizeTest/AppDelegate.m, sizetestproject/SizeTest/main.m
- Git tree state: captured
- Evidence fingerprint: fd53937675a264b1c8242e116c61b58281e85afa204938029f22217a723a2b40

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
