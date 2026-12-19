# google/app-metadata-encoder

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/app-metadata-encoder
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T00:12:05+00:00

## Project purpose

App Metadata Encoder is a tool to encode metadata into APKs or AABs for Android app stores (for example Google Play Store) to be read and analysed. It is available as a command line tool and also as a Java library. It is your responsibility to notify your users you are using this tool to encode metadata.

## Why this project is used

App Metadata Encoder is a tool to encode metadata into APKs or AABs for Android app stores (for example Google Play Store) to be read and analysed. It is available as a command line tool and also as a Java library. It is your responsibility to notify your users you are using this tool to encode metadata.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/android/tools/metadata/AabMetadataDecoder.java, src/main/java/com/android/tools/metadata/AabMetadataEncoder.java, src/main/java/com/android/tools/metadata/ApkMetadataDecoder.java, src/main/java/com/android/tools/metadata/ApkMetadataEncoder.java

## Setup and usage

- Usage: - Have Java 11 or later version installed.
- Usage: - Download the app_metadata_encoder.jar.
- Usage: - (Optionally) you can also download the source jar if you intend to use App Metadata Encoder as a library.
- Usage: The metadata is a list of key-value pairs that can be specified through
- Usage: --metadata= = repeated flag.
- Usage: The metadata **type** is a context for the metadata to be encoded into the APK
- Usage: or AAB. It is used for placing, encrypting and decrypting of the metadata
- Library usage: To use the tool as a Java library, you can add app_metadata_encoder.jar as a dependency in your Java project.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/app-metadata-encoder/blob/main/README.md
- README SHA: 771d03931a49d7b67d51ba1b885968e38f528836
- Manifests: build.gradle
- Sampled source files: src/main/java/com/android/tools/metadata/AabMetadataDecoder.java, src/main/java/com/android/tools/metadata/AabMetadataEncoder.java, src/main/java/com/android/tools/metadata/ApkMetadataDecoder.java, src/main/java/com/android/tools/metadata/ApkMetadataEncoder.java
- Git tree state: captured
- Evidence fingerprint: d8b45cf80a78193a3060ef9c67dc52cc08064ef796323a57518498c9f1807d0e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
