# NVIDIA/cudf-spark-jni

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/cudf-spark-jni
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:22:34+00:00

## Project purpose

This repository contains native support code for the NVIDIA cuDF plugin for Apache Spark.

## Why this project is used

NVIDIA cuDF plugin JNI For Apache Spark

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Cuda, Java, C++, Shell, CMake, Groovy, Python, Dockerfile, PowerShell
- Frameworks/libraries: Unknown / not established
- Dependency names: arrow-vector, build-helper-maven-plugin, cudf-spark-jni, exec-maven-plugin, guava, hadoop-client-api, hadoop-client-runtime, hilbert-curve, iceberg-core, junit-jupiter-api, junit-jupiter-engine, junit-jupiter-params, junit-platform-surefire-provider, jython-standalone, maven-antrun-plugin, maven-compiler-plugin, maven-jar-plugin, maven-javadoc-plugin, maven-resources-plugin, maven-shade-plugin, maven-source-plugin, maven-surefire-plugin, mockito-core, parquet-avro, slf4j-api, slf4j-simple, surefire-logger-api, zstd-jni
- Build/package tools: CMake configuration, Docker build configuration, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cpp/lib/include/cudf_spark/case_when.hpp, cpp/lib/include/cudf_spark/decimal_utils.hpp, cpp/lib/include/cudf_spark/exception_with_row_index.hpp, cpp/lib/include/cudf_spark/exception_with_row_index_utilities.hpp

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/cudf-spark-jni/blob/main/README.md
- README SHA: 6d5af12f75d5da3c0074bdab414a5ab1d643bd1a
- Manifests: pom.xml, ci/Dockerfile, cpp/lib/CMakeLists.txt, .github/workflows/action-helper/Dockerfile, cpp/lib/tests/CMakeLists.txt, src/main/cpp/CMakeLists.txt
- Sampled source files: cpp/lib/include/cudf_spark/case_when.hpp, cpp/lib/include/cudf_spark/decimal_utils.hpp, cpp/lib/include/cudf_spark/exception_with_row_index.hpp, cpp/lib/include/cudf_spark/exception_with_row_index_utilities.hpp
- Git tree state: captured
- Evidence fingerprint: 015a0d1777abada5ea29281af805741f5645630e42bd2046df3db3fa93ef6d53

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
