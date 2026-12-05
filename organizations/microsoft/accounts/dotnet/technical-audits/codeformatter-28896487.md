# dotnet/codeformatter

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/codeformatter
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T15:07:06+00:00

## Project purpose

***NOTE: This repo is archived. The replacement is dotnet/format.***

## Why this project is used

Tool that uses Roslyn to automatically rewrite the source to follow our coding styles

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, Batchfile, Groovy, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/CodeFormatter/CommandLineParser.cs, src/CodeFormatter/Program.cs, src/DeadRegions/OptionParser.cs, src/DeadRegions/Options.cs

## Setup and usage

- Installation: Download binaries from GitHub Releases
- Usage: In order get the usage, simply invoke the tool with no arguments:
- Usage: $ .\CodeFormatter.exe
- Usage: CodeFormatter [ ] [/file: ] [/nocopyright] [/c: [/copyright:file]
- Usage: - Rule types to use in addition to the default ones.
- Usage: Use ConvertTests to convert MSTest tests to xUnit.
- Usage: - Only apply changes to files with specified name.
- Usage: - Additional preprocessor configurations the formatter

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/dotnet/codeformatter/blob/main/README.md
- README SHA: 0da801f66044c9407d77c5d014a0fc6f110d01b1
- Manifests: none
- Sampled source files: src/CodeFormatter/CommandLineParser.cs, src/CodeFormatter/Program.cs, src/DeadRegions/OptionParser.cs, src/DeadRegions/Options.cs
- Git tree state: captured
- Evidence fingerprint: 399ccb9c42757ed1f996f7dddbff08444e78aba1ef14acb31ac2d2eca228d88d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
