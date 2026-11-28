# dotnet/Open-XML-SDK

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/Open-XML-SDK
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-28T21:24:09+00:00

## Project purpose

Open XML SDK ============

## Why this project is used

Open XML SDK by Microsoft

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/common/System/Collections/Concurrent/ConcurrentDictionary.cs, src/common/System/Collections/Generic/IReadOnlyCollection.cs, src/common/System/Collections/Generic/IReadOnlyDictionary.cs, src/common/System/Diagnostics/CodeAnalysis/ExperimentalAttribute.cs

## Setup and usage

No setup information established.

## Limitations and caveats

- Known Issues: - On .NET Core and .NET 5 and following, ZIP packages do not have a way to stream data. Thus, the working set can explode in certain situations. This is a known issue.
- Known Issues: - On .NET Framework, an IsolatedStorageException may be thrown under certain circumstances. This generally occurs when manipulating a large document in an environment with an AppDomain that does not have enough evidence. A sample with a workaround is available here.
- Reporting security issues and security bugs: Security issues and bugs should be reported privately, via email, to the Microsoft Security Response Center (MSRC) secure@microsoft.com. You should receive a response within 24 hours. If for some reason you do not, please follow up via email to ensure we received your original message. Further information, including the MSRC PGP key, can be found i

## Evidence and provenance

- README: https://github.com/dotnet/Open-XML-SDK/blob/main/README.md
- README SHA: 017de9265c0f1e561ee5c756ea3377edeb1492d2
- Manifests: none
- Sampled source files: src/common/System/Collections/Concurrent/ConcurrentDictionary.cs, src/common/System/Collections/Generic/IReadOnlyCollection.cs, src/common/System/Collections/Generic/IReadOnlyDictionary.cs, src/common/System/Diagnostics/CodeAnalysis/ExperimentalAttribute.cs
- Git tree state: captured
- Evidence fingerprint: e85032d92325ec8aed494941c00bca0f6ae807de2e51f3a5976978dd57128320

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
