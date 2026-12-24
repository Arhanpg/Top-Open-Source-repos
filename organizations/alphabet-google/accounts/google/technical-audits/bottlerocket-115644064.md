# google/bottlerocket

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/bottlerocket
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:22:58+00:00

## Project purpose

This is not an officially supported Google product.

## Why this project is used

This is not an officially supported Google product.

## Core features

- RV32IMC ISA, Privileged Architecture v1.10: RV32IMC ISA, Privileged Architecture v1.10
  - Evidence: README.md#Features
- 32-bit RISC-V base instruction set (‘RV32I’): 32-bit RISC-V base instruction set (‘RV32I’)
  - Evidence: README.md#Features
- Hardware integer multiplier/divider (‘M’ standard extension): Hardware integer multiplier/divider (‘M’ standard extension)
  - Evidence: README.md#Features
- 16-bit compressed instruction support (‘C’ standard extension): 16-bit compressed instruction support (‘C’ standard extension)
  - Evidence: README.md#Features
- Machine (‘M’) and user (‘U’) privilege modes: Machine (‘M’) and user (‘U’) privilege modes
  - Evidence: README.md#Features

## Technology stack

- Languages: Scala, Verilog, Makefile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/scala/bottlerocket/AXI4Lite.scala, src/main/scala/bottlerocket/BottleRocketCore.scala, src/main/scala/bottlerocket/BottleRocketGenerator.scala, src/main/scala/bottlerocket/DebugModuleFSM.scala

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/bottlerocket/blob/master/README.md
- README SHA: 65addbd36435c94635ef10a0c64684599febaeec
- Manifests: Makefile, test/Makefile
- Sampled source files: src/main/scala/bottlerocket/AXI4Lite.scala, src/main/scala/bottlerocket/BottleRocketCore.scala, src/main/scala/bottlerocket/BottleRocketGenerator.scala, src/main/scala/bottlerocket/DebugModuleFSM.scala
- Git tree state: captured
- Evidence fingerprint: b98d23f857bae09a6f5a17286c7c748a5986035ddd76e719ad1e49be94e8dda8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
