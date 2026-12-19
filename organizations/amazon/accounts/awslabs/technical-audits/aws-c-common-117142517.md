# awslabs/aws-c-common

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-c-common
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:44:51+00:00

## Project purpose

Core c99 package for AWS SDK for C. Includes cross-platform primitives, configuration, data structures, and error handling.

## Why this project is used

Core c99 package for AWS SDK for C. Includes cross-platform primitives, configuration, data structures, and error handling.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, Makefile, C++, CMake, Python, Kotlin, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file, CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: AWSCRTAndroidTestRunner/app/src/androidTest/java/software/amazon/awssdk/crt/awscrtandroidtestrunner/NativeTestFixture.kt, AWSCRTAndroidTestRunner/app/src/main/cpp/native-lib.cpp, verification/cbmc/proofs/lib/__init__.py, verification/cbmc/proofs/lib/print_tool_versions.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-c-common/blob/main/README.md
- README SHA: 4ff7e15a38027524b01eaf097883bd7b44503999
- Manifests: CMakeLists.txt, AWSCRTAndroidTestRunner/build.gradle, tests/CMakeLists.txt, AWSCRTAndroidTestRunner/app/build.gradle, bin/system_info/CMakeLists.txt, verification/cbmc/proofs/aws_add_size_checked/Makefile
- Sampled source files: AWSCRTAndroidTestRunner/app/src/androidTest/java/software/amazon/awssdk/crt/awscrtandroidtestrunner/NativeTestFixture.kt, AWSCRTAndroidTestRunner/app/src/main/cpp/native-lib.cpp, verification/cbmc/proofs/lib/print_tool_versions.py
- Git tree state: captured
- Evidence fingerprint: ff32fdb2164963101a09eee6016346bcba02fe35428878f65a2a95c13cdb8efe

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
