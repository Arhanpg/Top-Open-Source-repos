# microsoft/ApplicationInspector

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/ApplicationInspector
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:28:30+00:00

## Project purpose

Microsoft Application Inspector is a software source code characterization tool that helps **identify coding features of first or third party software components** based on well-known library/API calls and is helpful in security and non-security use cases. It uses hundreds of rules and regex patterns to surface interesting characteristics of source code to aid in determining **what the software is** or **what it does** from what file operations it uses, encryption, shell operations, cloud API's, frameworks and more and has received industry attention as a new and valuable contribution to OSS on [ZDNet](https://www.zdnet.com/article/microsoft-application-inspector-is-now-open-source-so-use-it-to-test-code-security/ ), SecurityWeek , CSOOnline , Linux.com/news , [HelpNetSecurity](https://www.helpnetsecurity.com/2020/01/17/microsoft-application-inspector/ ), Twitter and more and was first f

## Why this project is used

A source code analyzer built for surfacing features of interest and other characteristics to answer the question 'What's in the code?' quickly using static analysis with a json based rules engine. Ideal for scanning components before use or detecting feature level changes.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, JavaScript, Liquid, HTML, CSS, Smalltalk
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: AppInspector.Benchmarks/AnalyzeBenchmark.cs, AppInspector.Benchmarks/DistinctBenchmarks.cs, AppInspector.Benchmarks/Program.cs, AppInspector.Benchmarks/WriterBench.cs

## Setup and usage

- CLI Usage Information: > appinspector --help
- CLI Usage Information: ApplicationInspector.CLI 1.8.4-beta+976ee3cdd1
- CLI Usage Information: c Microsoft Corporation. All rights reserved.
- CLI Usage Information: analyze Inspect source directory/file/compressed file (.tgz|zip)
- CLI Usage Information: against defined characteristics
- CLI Usage Information: tagdiff Compares unique tag values between two source paths
- CLI Usage Information: exporttags Export the list of tags associated with the specified rules.
- CLI Usage Information: Does not scan source code.

## Limitations and caveats

- Platform Dependent Binary: - Download Application Inspector by selecting the pre-built package for the operating system of choice shown under the

## Evidence and provenance

- README: https://github.com/microsoft/ApplicationInspector/blob/main/README.md
- README SHA: 3bd2d15ae7459e8fcc011c05c83f2aef7d0ba5a6
- Manifests: none
- Sampled source files: AppInspector.Benchmarks/AnalyzeBenchmark.cs, AppInspector.Benchmarks/DistinctBenchmarks.cs, AppInspector.Benchmarks/Program.cs, AppInspector.Benchmarks/WriterBench.cs
- Git tree state: captured
- Evidence fingerprint: 8a62985d16ab9dc549893c79f762acf1cf567ef057bc731c3b20d320b4f619d0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
