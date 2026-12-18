# google/android-classyshark

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/android-classyshark
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T23:53:49+00:00

## Project purpose

ClassyShark is a standalone binary inspection tool for Android developers. It can reliably browse any Android executable and show important info such as class interfaces and members, dex counts and dependencies. ClassyShark supports multiple formats including libraries (.dex, .aar, .so), executables (.apk, .jar, .class) and all Android binary XMLs: AndroidManifest, resources, layouts etc.

## Why this project is used

Android and Java bytecode viewer

## Core features

No separately supported feature list extracted.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: ClassySharkWS/src/com/google/classyshark/Main.java, Samples/SampleGradle/src/main/java/Main.java, ClassySharkAndroid/app/src/androidTest/java/com/google/classysharkandroid/activities/classysharkandroid/ApplicationTest.java, ClassySharkAndroid/app/src/main/assets/prettify.js

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/android-classyshark/blob/master/README.md
- README SHA: e50094bf8686969b90c84acfa6940ece0550ad31
- Manifests: ClassySharkAndroid/build.gradle, ClassySharkWS/build.gradle, ClassySharkAndroid/app/build.gradle, Samples/SampleGradle/build.gradle
- Sampled source files: ClassySharkWS/src/com/google/classyshark/Main.java, Samples/SampleGradle/src/main/java/Main.java, ClassySharkAndroid/app/src/androidTest/java/com/google/classysharkandroid/activities/classysharkandroid/ApplicationTest.java, ClassySharkAndroid/app/src/main/assets/prettify.js
- Git tree state: captured
- Evidence fingerprint: 414cadb7a5e02839e1d14093d232b2e0870bb7398ae9198d7e4bc07c7a1bb975

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
