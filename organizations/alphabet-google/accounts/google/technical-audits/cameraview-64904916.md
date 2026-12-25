# google/cameraview

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/cameraview
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:00:08+00:00

## Project purpose

CameraView is deprecated. No more development will be taking place.

## Why this project is used

[DEPRECATED] Easily integrate Camera features into your Android app

## Core features

- Camera preview by placing it in a layout XML (and calling the start method): Camera preview by placing it in a layout XML (and calling the start method)
  - Evidence: README.md#Features
- Configuration by attributes: Configuration by attributes
  - Evidence: README.md#Features
- Aspect ratio (app:aspectRatio): Aspect ratio (app:aspectRatio)
  - Evidence: README.md#Features
- Auto-focus (app:autoFocus): Auto-focus (app:autoFocus)
  - Evidence: README.md#Features
- Flash (app:flash): Flash (app:flash)
  - Evidence: README.md#Features

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: demo/src/main/java/com/google/android/cameraview/demo/AspectRatioFragment.java, demo/src/main/java/com/google/android/cameraview/demo/MainActivity.java, library/src/androidTest/java/com/google/android/cameraview/AspectRatioInstrumentationTest.java, library/src/androidTest/java/com/google/android/cameraview/AspectRatioIsCloseTo.java

## Setup and usage

- Usage: <com.google.android.cameraview.CameraView
- Usage: android:id="@+id/camera"
- Usage: android:layout_width="match_parent"
- Usage: android:layout_height="wrap_content"
- Usage: android:keepScreenOn="true"
- Usage: android:adjustViewBounds="true"
- Usage: app:aspectRatio="4:3"
- Usage: protected void onResume() {

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/cameraview/blob/master/README.md
- README SHA: 8bbb8ed15f019554e3452f45d80be0fcc9cf6d90
- Manifests: build.gradle, demo/build.gradle, library/build.gradle
- Sampled source files: demo/src/main/java/com/google/android/cameraview/demo/AspectRatioFragment.java, demo/src/main/java/com/google/android/cameraview/demo/MainActivity.java, library/src/androidTest/java/com/google/android/cameraview/AspectRatioInstrumentationTest.java, library/src/androidTest/java/com/google/android/cameraview/AspectRatioIsCloseTo.java
- Git tree state: captured
- Evidence fingerprint: 87c5630bca74afabf7737bbb362a858962e36cf57ab11b13e115cf06b44bf5ff

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
