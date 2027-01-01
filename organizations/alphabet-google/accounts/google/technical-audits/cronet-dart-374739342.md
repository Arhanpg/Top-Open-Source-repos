# google/cronet.dart

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/cronet.dart
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:25:28+00:00

## Project purpose

⚠️ This project has been superseeded by https://pub.dev/packages/cronet_http.

## Why this project is used

This package binds to Cronet's native API to expose them in Dart.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Dart, C++, CMake, C, Python, Ruby, Kotlin, HTML, Objective-C, Objective-C++
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file, CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: benchmark/test_servers/flask/app.py, example/flutter/windows/runner/main.cpp, android/src/main/kotlin/dev/google/cronet/CronetPlugin.kt, example/flutter/android/app/src/main/kotlin/dev/google/cronet_example/MainActivity.kt

## Setup and usage

- Usage: 1. Add package as a dependency in your pubspec.yaml.
- Usage: 2. Run this from the root of your project.
- Usage: flutter pub run cronet:setup # Downloads the cronet binaries.
- Usage: We need to use flutter pub even if we want to use it with Dart CLI. See for further details.
- Usage: **Note for Android:** Remember to Add the following permissions in AndroidManifest.xml file.
- Usage: Optionally, enable cleartext traffic by adding android:usesCleartextTraffic="true" to AndroidManifest.xml file.
- Usage: import 'package:cronet/cronet.dart';
- Usage: **Note:** Internet connection is required to download cronet binaries.

## Limitations and caveats

- Supported Platforms: Currently, Mobile and Desktop Platforms (Linux, Windows and MacOS \* ) are supported.
- Supported Platforms: \* MacOS is supported in Dart CLI platform only. Flutter compatible version coming soon.

## Evidence and provenance

- README: https://github.com/google/cronet.dart/blob/main/README.md
- README SHA: 3a482db5debed253039922287e9f93b10b129ed1
- Manifests: android/build.gradle, linux/CMakeLists.txt, src/CMakeLists.txt, windows/CMakeLists.txt, third_party/cronet_sample/CMakeLists.txt, example/flutter/android/build.gradle
- Sampled source files: benchmark/test_servers/flask/app.py, example/flutter/windows/runner/main.cpp, android/src/main/kotlin/dev/google/cronet/CronetPlugin.kt, example/flutter/android/app/src/main/kotlin/dev/google/cronet_example/MainActivity.kt
- Git tree state: captured
- Evidence fingerprint: 6d7991eddf33eb24d34f72d47ddbfe5387076ce1db889c5d2bd69c76d73950bb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
