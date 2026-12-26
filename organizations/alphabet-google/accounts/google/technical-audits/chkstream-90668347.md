# google/chkstream

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/chkstream
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T09:13:56+00:00

## Project purpose

**Checked Exception Streams** (ChkStreams) adds checked exception support to the Java 8 Stream API.

## Why this project is used

Checked exception support in Java 8 streams via decorator.

## Core features

- Adds checked exception support to the familiar Streams API!: Adds checked exception support to the familiar Streams API!
  - Evidence: README.md#Features
- Exceptions are enforced by the compiler in the usual way, and need only be: Exceptions are enforced by the compiler in the usual way, and need only be
  - Evidence: README.md#Features
- Can be converted to/from regular Java Streams (See ChkStreams#of(Stream): Can be converted to/from regular Java Streams (See ChkStreams#of(Stream)
  - Evidence: README.md#Features
- All primitive specializations of Stream are supported without boxing (See: All primitive specializations of Stream are supported without boxing (See
  - Evidence: README.md#Features
- (Optional) support for the: (Optional) support for the
  - Evidence: README.md#Features
- May cause you to barf rainbows.: May cause you to barf rainbows.
  - Evidence: README.md#Features

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: genlib/__init__.py, genlib/gen.py, genlib/mako_template.py

## Setup and usage

- Usage: ChkStreams extends the existing Java 8 Stream API. To use it, simply:
- Usage: 1. Wrap any Stream using ChkStreams.of(Stream) to get a ChkStream.
- Usage: 2. Declare one or more checked exceptions by calling
- Usage: ChkStream#canThrow(Exception), so that subsequent stream operations will
- Usage: allow that Exception.
- Usage: 3. Use the same Stream API you're used to (except now your lambdas can throw the
- Usage: declared exceptions!)
- Usage: 4. Handle the checked exceptions in the usual way (catch or declare thrown) in

## Limitations and caveats

- Limitations: * A maximum of 5 checked exceptions may be added to a ChkStream.
- Limitations: * No interfaces in common with Stream or between ChkStreams with different
- Limitations: numbers of exceptions.

## Evidence and provenance

- README: https://github.com/google/chkstream/blob/master/README.md
- README SHA: 8e9a5e40fec919a7cd60fd48df47e1bbe13377c8
- Manifests: build.gradle, third_party/openjdk/common/build.gradle, third_party/openjdk/java8/build.gradle, third_party/openjdk/streamsupport/build.gradle
- Sampled source files: genlib/gen.py, genlib/mako_template.py
- Git tree state: captured
- Evidence fingerprint: 892e5076fe6fef92bcb98dabbd5f5080b7afa0df9346af2df897f6fd804d8cb2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
