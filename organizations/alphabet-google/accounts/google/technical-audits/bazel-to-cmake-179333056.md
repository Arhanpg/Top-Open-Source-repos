# google/bazel-to-cmake

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/bazel-to-cmake
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T09:13:07+00:00

## Project purpose

This project converts Bazel BUILD and WORKSPACE files to CMakeLists.txt. The Bazel BUILD file serves as your source of truth, and this tool generates an idiomatic CMakeLists.txt so users can do a CMake-based build.

## Why this project is used

This project converts Bazel BUILD and WORKSPACE files to CMakeLists.txt. The Bazel BUILD file serves as your source of truth, and this tool generates an idiomatic CMakeLists.txt so users can do a CMake-based build.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: bazel_to_cmake.py

## Setup and usage

- Usage: From the root directory of a Bazel project (where your BUILD and
- Usage: WORKSPACE files live) run the following command.
- Usage: $ path/to/bazel_to_cmake.py CMakeLists.txt
- Usage: You can check the generated CMakeLists.txt file into your repository
- Usage: if you wish. If you take this approach you will probably want a test
- Usage: that ensures it stays up-to-date with your Bazel BUILD file. You
- Usage: may even want to create a cc_test() in Bazel that runs the CMake
- Usage: build to continuously verify that it works.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/bazel-to-cmake/blob/master/README.md
- README SHA: 085bbc99a0eda949b10ff9ae0ea4ba9feadf8def
- Manifests: none
- Sampled source files: bazel_to_cmake.py
- Git tree state: captured
- Evidence fingerprint: 39584104146435f2e3ed374137141a538eca0b80e7e9b2cdf57d7469a06c856d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
