# google/archive-patcher

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/archive-patcher
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:29:15+00:00

## Project purpose

Copyright 2016 Google Inc. All rights reserved.

## Why this project is used

Automatically exported from code.google.com/p/archive-patcher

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

Architecture is not interpreted in evidence-only mode. Sampled source files: applier/src/main/java/com/google/archivepatcher/applier/bsdiff/BsDiffDeltaApplier.java, applier/src/main/java/com/google/archivepatcher/applier/bsdiff/BsPatch.java, applier/src/main/java/com/google/archivepatcher/applier/DeltaApplier.java, applier/src/main/java/com/google/archivepatcher/applier/DeltaDescriptor.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Compatibility Window: A compatibility window specifies a compression algorithm along with a range of versions and platforms upon which it is known to produce predictable and consistent output. That is, all implementations within a given compatibility window must produce *identical output* for any *identical inputs* consisting of bytes to be compressed along with the com
- Compatibility Window: In File-by-File v1, there is only one compatibility window defined. It is **the default deflate compatibility window**, having **ID=0** (all other values reserved for future expansion), and it specifies the following configuration:
- Compatibility Window: * Algorithm: deflate (zlib)
- Compatibility Window: * Window length: 32,768 bytes (hardcoded and implied, not explicitly set)
- Compatibility Window: * Valid compression levels: 1 through 9 (0 means store, and is unused)
- Compatibility Window: * Valid strategies: 0, 1, or 2 (java.util.zip does not support any later strategies)
- Compatibility Window: * Valid wrapping modes: wrap, nowrap
- Compatibility Window: The default compatibility window is compatible with the following runtime environments based on empirical testing. Other environments may be compatible, but the ones in this table are known to be.

## Evidence and provenance

- README: https://github.com/google/archive-patcher/blob/master/README.md
- README SHA: 9dd0b844f79f69952e49b967f0a288b1711cd864
- Manifests: build.gradle, applier/build.gradle, explainer/build.gradle, generator/build.gradle, integrationtest/build.gradle, shared/build.gradle
- Sampled source files: applier/src/main/java/com/google/archivepatcher/applier/bsdiff/BsDiffDeltaApplier.java, applier/src/main/java/com/google/archivepatcher/applier/bsdiff/BsPatch.java, applier/src/main/java/com/google/archivepatcher/applier/DeltaApplier.java, applier/src/main/java/com/google/archivepatcher/applier/DeltaDescriptor.java
- Git tree state: captured
- Evidence fingerprint: a88c60f50367afc80273eee7624b54b436de1d988fec0d6ff7d9b6f3012f655e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
