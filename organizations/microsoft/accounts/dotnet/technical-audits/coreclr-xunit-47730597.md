# dotnet/coreclr.xunit

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/coreclr.xunit
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T02:02:33+00:00

## Project purpose

This runner supports xUnit.net tests for dotnet 4.5.1+, and dotnet Core 5+ (this includes ASP.NET 5+).

## Why this project is used

xUnit.net runner for CoreCLR unit test projects

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, PowerShell, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/dotnet-test-xunit/BinaryWriterTestDiscoverySink.cs, src/dotnet-test-xunit/BinaryWriterTestExecutionSink.cs, src/dotnet-test-xunit/BinaryWriterTestSink.cs, src/dotnet-test-xunit/CommandLine.cs

## Setup and usage

- Usage: To install this package, ensure your project.json contains the following lines:
- Usage: "dotnet-test-xunit": "2.1.0-*"
- Usage: "testRunner": "dotnet-test-xunit"
- Usage: To run tests from the command line, use the following.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/dotnet/coreclr.xunit/blob/master/README.md
- README SHA: c9f0ec5fea2fad4b43053c5b93b87f3cdec00b07
- Manifests: none
- Sampled source files: src/dotnet-test-xunit/BinaryWriterTestDiscoverySink.cs, src/dotnet-test-xunit/BinaryWriterTestExecutionSink.cs, src/dotnet-test-xunit/BinaryWriterTestSink.cs, src/dotnet-test-xunit/CommandLine.cs
- Git tree state: captured
- Evidence fingerprint: acb1387183fc1c9bd80e09f85d732acd18a5140b89a12ae1b39cdd502f62dfab

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
