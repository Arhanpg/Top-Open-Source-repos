# google/coapblaster

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/coapblaster
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T21:49:21+00:00

## Project purpose

CoapBlaster ===========

## Why this project is used

A Java Library for implementing CoAP clients and servers.

## Core features

- Full RFC7252 support for the Constrained Application Protocol: Full RFC7252 support for the Constrained Application Protocol
  - Evidence: README.md#Current Features
- Retransmission/deduplication support: Retransmission/deduplication support
  - Evidence: README.md#Current Features
- Tunable transmission parameters: Tunable transmission parameters
  - Evidence: README.md#Current Features
- API allows for both asynchronous and synchronous usage: API allows for both asynchronous and synchronous usage
  - Evidence: README.md#Current Features
- Supports sending and receiving asynchronous CoAP responses: Supports sending and receiving asynchronous CoAP responses
  - Evidence: README.md#Current Features
- Effortless RFC7641 observation support: Effortless RFC7641 observation support
  - Evidence: README.md#Current Features
- Support for block2 transfers on both client and server interfaces: Support for block2 transfers on both client and server interfaces
  - Evidence: README.md#Current Features
- Support for parsing and composing RFC6690-style link formats: Support for parsing and composing RFC6690-style link formats
  - Evidence: README.md#Current Features
- Support for diverting client requests through a CoAP proxy: Support for diverting client requests through a CoAP proxy
  - Evidence: README.md#Current Features

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: auto-value, auto-value-annotations, cbor, checker-qual, coap, doclava, error_prone_annotations, error_prone_core, guava, joda-time, jsr305, junit-jupiter-api, junit-jupiter-engine, maven-compiler-plugin, maven-javadoc-plugin, maven-surefire-plugin, mockito-core, oss-parent, plexus-compiler-javac-errorprone
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/google/iot/coap/AbstractLayer.java, src/main/java/com/google/iot/coap/AbstractLocalEndpoint.java, src/main/java/com/google/iot/coap/BadOptionException.java, src/main/java/com/google/iot/coap/BadRequestException.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/coapblaster/blob/master/README.md
- README SHA: 413516dc40106f0f4259208bf8bc6ac1e3dc7fe1
- Manifests: pom.xml
- Sampled source files: src/main/java/com/google/iot/coap/AbstractLayer.java, src/main/java/com/google/iot/coap/AbstractLocalEndpoint.java, src/main/java/com/google/iot/coap/BadOptionException.java, src/main/java/com/google/iot/coap/BadRequestException.java
- Git tree state: captured
- Evidence fingerprint: 1fadc5bfe546f399cda34051c088fe69295c5783267a07c3c1ecfc9325aa887c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
