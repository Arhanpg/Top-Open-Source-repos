# google/Accessibility-Test-Framework-for-Android

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/Accessibility-Test-Framework-for-Android
- Default branch: master
- Repository ID: 42338931
- Audit status: manual_reviewed
- Manual review scope: upstream README and primary build/package manifest inspected; sampled implementation files recorded in the existing dossier but not line-by-line reviewed; no build, test, live API call or runtime integration executed.
- Confidence: high for README-described features; medium for dependency/runtime interpretation.

## Project purpose

A Java Android library that collects automated accessibility checks for Android View hierarchies and AccessibilityNodeInfo objects, helping developers detect common accessibility issues.

## Why this project is used

Android developers use it in automated tests to identify common accessibility problems, such as missing View content descriptions, while retaining human review for checks that require semantic judgment.

## Core features

- **View and accessibility-node checks:** The library exposes checks over Android View objects and AccessibilityNodeInfo objects derived from views.
- **Hierarchy inspection:** AccessibilityHierarchyAndroid builds a representation of a View hierarchy for checks.
- **Preset check collections:** AccessibilityCheckPreset provides named collections of checks, including the LATEST preset.
- **Structured results and error filtering:** Checks return AccessibilityHierarchyCheckResult values; AccessibilityCheckResultUtils can filter results by type such as ERROR.
- **Gradle build and Android library publishing:** The project includes a Gradle wrapper and build.gradle configuration to build the Android library and publish its AAR.

## Technology stack

- Languages: Java
- Frameworks/libraries: Android SDK; Android library APIs
- Dependencies: Protocol Buffers plugin/compiler configuration; full runtime dependency list not inferred from README
- Build/package tools: Gradle wrapper, Android Gradle Plugin 3.5.4, Protocol Buffers Gradle plugin 0.8.14, Maven Publish
- Runtimes: Android runtime; Java source/target compatibility 1.8
- Databases/storage: Not applicable / not established
- Infrastructure: Not established
- Platforms: Android min SDK 19; compile SDK 34; target SDK 34

## Setup and usage

- Build with the supplied wrapper using `./gradlew build` or import the project into Android Studio.
- For a View, construct an AccessibilityHierarchyAndroid instance, retrieve a check preset and run each check over the hierarchy.
- Filter results for ERROR entries and surface them in the test when errors are present.

## Limitations and caveats

- Automated checks cannot judge whether the wording of a contentDescription makes sense to all users; the README explicitly says some checks require human judgment.
- The committed Gradle file uses older Android Gradle Plugin 3.5.4 with compile/target SDK 34; compatibility with current toolchains was not tested.
- No build or Android instrumentation tests were run in this review.

## Evidence and provenance

- Upstream README: https://github.com/google/Accessibility-Test-Framework-for-Android/blob/master/README.md
- README blob SHA recorded in the catalogue: `90a2a886cca0dddf08da677487919b6f8ec2ea1b`
- Primary manifest inspected: [build.gradle](https://github.com/google/Accessibility-Test-Framework-for-Android/blob/master/build.gradle)
- Repository ownership: company association is verified from the configured account mapping (`google`).
- Manual review scope is limited to the listed documentation and manifest evidence. No build, tests, runtime behaviour, deployment, benchmark or security scan was run.
