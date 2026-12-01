# dotnet/WatsonTcp

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/WatsonTcp
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T09:09:10+00:00

## Project purpose

WatsonTcp is the fastest, easiest, most efficient way to build TCP-based clients and servers in C# with integrated framing, reliable transmission, and fast disconnect detection.

## Why this project is used

WatsonTcp is the easiest way to build TCP-based clients and servers in C#.

## Core features

- Settings.MaxHeaderSize (client and server, default 256KB) guards against memory exhaustion from oversized or malicious headers: Settings.MaxHeaderSize (client and server, default 256KB) guards against memory exhaustion from oversized or malicious headers
  - Evidence: README.md#New Features
- Settings.EnforceMaxConnections (server, default true) actively rejects connections at capacity; set to false for legacy behavior: Settings.EnforceMaxConnections (server, default true) actively rejects connections at capacity; set to false for legacy behavior
  - Evidence: README.md#New Features

## Technology stack

- Languages: C#, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Test.Aot/Program.cs, src/Test.Automated/Program.cs, src/Test.Client/Client.cs, src/Test.ClientStream/ClientStream.cs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/dotnet/WatsonTcp/blob/main/README.md
- README SHA: df37b9b7b5c70c4ccfe7492a527b74e7dfa6c0e4
- Manifests: none
- Sampled source files: src/Test.Aot/Program.cs, src/Test.Automated/Program.cs, src/Test.Client/Client.cs, src/Test.ClientStream/ClientStream.cs
- Git tree state: captured
- Evidence fingerprint: 0e7a3e57fcd286eb08e0de50c25d2d01d291d6fab48f506f2fce3595fa6f98c0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
