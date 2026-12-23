# GoogleCloudPlatform/cloud-profiler-java

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-profiler-java
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:10:21+00:00

## Project purpose

This repository contains source code for the Google Cloud Profiler Java agent.

## Why this project is used

Cloud Profiler Java agent is a tool that continuously gathers CPU usage information from Java applications

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Makefile, Dockerfile, Shell, Linker Script
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/clock.h, src/cloud_env.cc, src/cloud_env.h, src/entry.cc

## Setup and usage

- Installation: Most users should install the pre-built agent:
- Installation: wget -q -O- https://storage.googleapis.com/cloud-profiler/java/latest/profiler_java_agent.tar.gz \
- Installation: | sudo tar xzv -C /opt/cprof
- Installation: Google Cloud Profiler Java profiling doc
- Installation: for detailed and most up-to-date guide on installing and using the agent.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-profiler-java/blob/master/README.md
- README SHA: f348a4c4e35949434e2bc11887a821a0e14a989d
- Manifests: Dockerfile, Makefile, third_party/googleapis/Makefile, third_party/googleapis/.kokoro/Dockerfile
- Sampled source files: src/clock.h, src/cloud_env.cc, src/cloud_env.h, src/entry.cc
- Git tree state: captured
- Evidence fingerprint: 170e97df52e156b885c232cab76d026c4364ef578e83026838a84545dff36212

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
