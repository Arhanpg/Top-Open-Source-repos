# Tencent/MLeaksFinder

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/MLeaksFinder
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T15:15:18+00:00

## Project purpose

中文介绍 | FAQ中文

## Why this project is used

Find memory leaks in your iOS app at develop time.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: MLeaksFinder/MLeakedObjectProxy.h, MLeaksFinder/MLeakedObjectProxy.m, MLeaksFinder/MLeaksFinder.h, MLeaksFinder/MLeaksMessenger.h

## Setup and usage

- Installation: MLeaksFinder comes into effect after pod install, there is no need to add any code nor to import any header file.
- Installation: *WARNING: FBRetainCycleDetector is removed from the podspec due to Facebook's BSD-plus-Patents license. If you want to use FBRetainCycleDetector to find retain cycle, add pod 'FBRetainCycleDetector' to your project's Podfile and turn the macro MEMORY_LEAKS_FINDER_RETAIN_CYCLE_ENABLED on in MLeaksFinder.h.*
- Usage: MLeaksFinder can automatically find leaks in UIView and UIViewController objects. When leaks happening, it will present an alert with the leaked object in its View-ViewController stack.
- Usage: MyTableViewController,
- Usage: UITableViewWrapperView,
- Usage: For the above example, we are sure that objects of MyTableViewController, UITableView, UITableViewWrapperView are deallocated successfully, but not the objects of MyTableViewCell.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/MLeaksFinder/blob/master/README.md
- README SHA: 9ce3af01d9aacc18e34d818d8bc0361a17ed3a60
- Manifests: none
- Sampled source files: MLeaksFinder/MLeakedObjectProxy.h, MLeaksFinder/MLeakedObjectProxy.m, MLeaksFinder/MLeaksFinder.h, MLeaksFinder/MLeaksMessenger.h
- Git tree state: captured
- Evidence fingerprint: 5e0177a3468f9148efb8a158fb7e6533f488da5b9daa37cd11b3507b22a5b3eb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
