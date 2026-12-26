# microsoft/BogusDependencies

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/BogusDependencies
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:19:46+00:00

## Project purpose

BogusDependencies provides common code for analyzing C# compiler and MSVC C++ linker outputs to determine which inputs are not actually necessary to building the final output. These bogus dependencies can then be surfaced in tooling to feed back to developers to help reduce package and project-to-project references. This reduces the complexity and depth of the build dependency graph along with reducing file I/O and processing during the build, resulting in lower overall build time.

## Why this project is used

BogusDependencies provides common code for analyzing C# compiler and MSVC C++ linker outputs to determine which inputs are not actually necessary to building the final output. These bogus dependencies can then be surfaced in tooling to feed back to developers to help reduce package and project-to-project references. This reduces the complexity and depth of the build dependency graph along with reducing file I/O and processing during the build, resulting in lower overall build time.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, PowerShell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Lib/Resources.Designer.cs, src/Lib/UsedAssemblyReferencesAnalyzerAnalyzer.cs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/BogusDependencies/blob/main/README.md
- README SHA: 881e1a01628ca0c249bcfa66ddd054da510bc2e3
- Manifests: none
- Sampled source files: src/Lib/Resources.Designer.cs, src/Lib/UsedAssemblyReferencesAnalyzerAnalyzer.cs
- Git tree state: captured
- Evidence fingerprint: ec66f083600e3243a3431ea3a8b3b3e7d83a2402bdad8d40f2b2859a8c5991ab

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
