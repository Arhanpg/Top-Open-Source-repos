# google/binexport

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/binexport
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:37:09+00:00

## Project purpose

Copyright 2011-2026 Google LLC.

## Why this project is used

Export disassemblies into Protocol Buffers

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, C, Java, CMake, Shell, Dockerfile, Perl, Pawn, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file, CMake configuration, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: boost_parts/boost/core/addressof.hpp, boost_parts/boost/core/alloc_construct.hpp, boost_parts/boost/core/allocator_access.hpp, boost_parts/boost/core/allocator_traits.hpp

## Setup and usage

- Verifying the installation version: 1. In IDA, select Help|About programm...
- Verifying the installation version: 3. If installed correctly, the following dialog box appears:
- Verifying the installation version: 1. Start Binary Ninja
- Verifying the installation version: 2. Select the Log native dock. If this is not visible, enable it via
- Verifying the installation version: View|Native Docks|Show Log.
- Verifying the installation version: 3. If installed correctly, the log window contains a line similar to this one:
- Verifying the installation version: BinExport 12 (@internal, Jan 3 2023), (c)2004-2011 zynamics GmbH, (c)2011-2024 Google LLC.
- Verifying the installation version: 2. Select File|Install Extensions...

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/binexport/blob/main/README.md
- README SHA: 0298709a14e88c75216daa2dec6fb82f1dea0be6
- Manifests: CMakeLists.txt, binaryninja/CMakeLists.txt, ida/CMakeLists.txt, java/build.gradle, tools/CMakeLists.txt, kokoro/docker/debian9-clang/Dockerfile
- Sampled source files: boost_parts/boost/core/addressof.hpp, boost_parts/boost/core/alloc_construct.hpp, boost_parts/boost/core/allocator_access.hpp, boost_parts/boost/core/allocator_traits.hpp
- Git tree state: captured
- Evidence fingerprint: 12707dc691332a286252ef5575d7af34160cf1759d46b315c4458faab8dfa95d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
