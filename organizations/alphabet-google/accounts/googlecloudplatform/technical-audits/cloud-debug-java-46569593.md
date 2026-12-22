# GoogleCloudPlatform/cloud-debug-java

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-debug-java
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:36:28+00:00

## Project purpose

Snapshot debugger agent for Java 7, Java 8 and Java 11.

## Why this project is used

Java Cloud Debugger

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Java, Starlark, GAP, Makefile, Smarty, Shell, Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: asm, cdbg_internals_class_loader, cdbg_jar_splitter_tool, cdbg_java_agent_internals, freemarker, gson, guava, jni_proxy_code_gen_tool, maven-assembly-plugin, maven-compiler-plugin, maven-resources-plugin, snakeyaml
- Build/package tools: Docker build configuration, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/agent/agent_thread.h, src/agent/array_expression_evaluator.cc, src/agent/array_expression_evaluator.h, src/agent/array_reader.h

## Setup and usage

- Installation: The easiest way to install the Java debugger agent is to download the pre-built
- Installation: package from the Internet.
- Installation: **For most enviroments, use:**
- Installation: wget -qO- https://github.com/GoogleCloudPlatform/cloud-debug-java/releases/latest/download/cdbg_java_agent_gce.tar.gz | \
- Installation: **For Google App Engine Java 8 Standard Environment:**
- Installation: wget -qO- https://github.com/GoogleCloudPlatform/cloud-debug-java/releases/latest/download/cdbg_java_agent_gae_java8.tar.gz | \
- Installation: Alternatively you can build the Java debugger agent from source code:
- Installation: git clone https://github.com/GoogleCloudPlatform/cloud-debug-java.git

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-debug-java/blob/main/README.md
- README SHA: 2a5609f5ef5d7276c6c43db630a35df840bdb1fe
- Manifests: alpine/Dockerfile, src/agent/Makefile, src/codegen/pom.xml, third_party/antlr/Makefile, third_party/jar_splitter/pom.xml, src/agent/internals-class-loader/pom.xml
- Sampled source files: src/agent/agent_thread.h, src/agent/array_expression_evaluator.cc, src/agent/array_expression_evaluator.h, src/agent/array_reader.h
- Git tree state: captured
- Evidence fingerprint: 06a9133399b6101527aa1aed058cf7ae31b87df9b8753fb3d0dacf5cbb6b56af

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
