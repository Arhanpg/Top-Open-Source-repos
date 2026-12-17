# google/allocation-instrumenter

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/allocation-instrumenter
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T08:52:13+00:00

## Project purpose

The Allocation Instrumenter is a Java agent written using the [java.lang.instrument][] API and [ASM][]. Each allocation in your Java program is instrumented; a user-defined callback is invoked on each allocation.

## Why this project is used

A Java agent that rewrites bytecode to instrument allocation sites

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Starlark, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/google/monitoring/runtime/instrumentation/AllocationClassAdapter.java, src/main/java/com/google/monitoring/runtime/instrumentation/AllocationInstrumenter.java, src/main/java/com/google/monitoring/runtime/instrumentation/AllocationMethodAdapter.java, src/main/java/com/google/monitoring/runtime/instrumentation/AllocationRecorder.java

## Setup and usage

- Basic usage: In order to write your own allocation tracking code, you have to implement the
- Basic usage: Sampler interface and pass an instance of that to
- Basic usage: AllocationRecorder.addSampler():
- Basic usage: AllocationRecorder.addSampler(new Sampler() {
- Basic usage: public void sampleAllocation(int count, String desc, Object newObj, long size) {
- Basic usage: System.out.println("I just allocated the object " + newObj +
- Basic usage: " of type " + desc + " whose size is " + size);
- Basic usage: if (count != -1) { System.out.println("It's an array of size " + count); }

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/allocation-instrumenter/blob/master/README.md
- README SHA: c0865e5a00162a75d4a82595cc4f0f61e33d394e
- Manifests: none
- Sampled source files: src/main/java/com/google/monitoring/runtime/instrumentation/AllocationClassAdapter.java, src/main/java/com/google/monitoring/runtime/instrumentation/AllocationInstrumenter.java, src/main/java/com/google/monitoring/runtime/instrumentation/AllocationMethodAdapter.java, src/main/java/com/google/monitoring/runtime/instrumentation/AllocationRecorder.java
- Git tree state: captured
- Evidence fingerprint: 5dd6ac5551cdb6d9efa586b246090905209b81c4be684e23ee92cc57e4eab912

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
