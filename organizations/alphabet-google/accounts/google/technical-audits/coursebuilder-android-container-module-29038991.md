# google/coursebuilder-android-container-module

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/coursebuilder-android-container-module
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:11:32+00:00

## Project purpose

This module allows your users to write Android code on the web and get results in their browser, without intalling or configuring anything. It is not an official Google product.

## Why this project is used

This module allows your users to write Android code on the web and get results in their browser, without intalling or configuring anything. It is not an official Google product.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, JavaScript, Java, Shell, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: android/server.py, android/projects/Example/app/src/androidTest/java/com/google/johncox/example/ApplicationTest.java, android/projects/Example/app/src/androidTest/java/com/google/johncox/example/ScreenshotTest.java, android/projects/Example/app/src/main/java/com/google/johncox/example/MyActivity.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: In addition to the limitations of the [Course Builder Balancer Module] --
- Limitations: specifically, that securing wire transport is left up to the deployment
- Limitations: administrator because different deployments will have different security
- Limitations: requirements -- this module has the following major limitations.
- Limitations: 1. Worker builds and code execution are both single threaded and lock guarded.
- Limitations: This means a single worker may only build/run one task at a time (though it can
- Limitations: handle other requests, like the balancer polling for past task results,
- Limitations: concurrently with each other and with the build/run task). Multiple, concurrent

## Evidence and provenance

- README: https://github.com/google/coursebuilder-android-container-module/blob/master/README.md
- README SHA: a769849cc3e24af860cfd0aad2fcfb753c65bbf0
- Manifests: android/projects/Example/build.gradle, android/projects/Sample/build.gradle, android/projects/Example/app/build.gradle, android/projects/Sample/app/build.gradle
- Sampled source files: android/server.py, android/projects/Example/app/src/androidTest/java/com/google/johncox/example/ApplicationTest.java, android/projects/Example/app/src/androidTest/java/com/google/johncox/example/ScreenshotTest.java, android/projects/Example/app/src/main/java/com/google/johncox/example/MyActivity.java
- Git tree state: captured
- Evidence fingerprint: 39a0d08289c44c838d5f70387fea955b6ba7389b170e1e24ea7bb4dc4f7d036e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
