# dotnet/dotnet-wasi-sdk

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/dotnet-wasi-sdk
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T17:17:05+00:00

## Project purpose

**This repository is now archived. Many of the experiments that started in this repository have made their way into .NET runtime during .NET 8. You can read more about these changes in the following blog post: https://devblogs.microsoft.com/dotnet/extending-web-assembly-to-the-cloud/**

## Why this project is used

An SDK for building .NET projects as standalone WASI-compliant modules

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, C
- Frameworks/libraries: Unknown / not established
- Dependency names: anyhow, tiny_http, wasmtime, wasmtime-wasi
- Build/package tools: Cargo manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: samples/webserver-wasi-host/src/main.rs, src/Wasi.Sdk/native/main.c, samples/webserver-wasi-host/src/server.rs, src/Wasi.AspNetCore.BundledFiles/native/interop.c

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/dotnet/dotnet-wasi-sdk/blob/main/README.md
- README SHA: 8d9240e5491790adb476ff79674d2b8df6e0bbe7
- Manifests: samples/webserver-wasi-host/Cargo.toml
- Sampled source files: samples/webserver-wasi-host/src/main.rs, src/Wasi.Sdk/native/main.c, samples/webserver-wasi-host/src/server.rs, src/Wasi.AspNetCore.BundledFiles/native/interop.c
- Git tree state: captured
- Evidence fingerprint: ab729c51bd4855a36f3f270fb7524c89f89330e4b1acf18393e53365c808dec8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
