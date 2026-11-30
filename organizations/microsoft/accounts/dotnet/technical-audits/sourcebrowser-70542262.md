# dotnet/SourceBrowser

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/SourceBrowser
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T16:18:02+00:00

## Project purpose

Source browser website generator that powers https://referencesource.microsoft.com, http://source.roslyn.io, https://source.dot.net, and others.

## Why this project is used

Source browser website generator that powers http://referencesource.microsoft.com and http://source.roslyn.io

## Core features

- Solution Explorer - contents of projects merged into single tree on the left: Solution Explorer - contents of projects merged into single tree on the left
  - Evidence: README.md#Features
- coloring for C#, VB, MSBuild, XAML and TypeScript: coloring for C#, VB, MSBuild, XAML and TypeScript
  - Evidence: README.md#Features
- Go To Definition (click on a reference): Go To Definition (click on a reference)
  - Evidence: README.md#Features
- Find All Reference (click on a definition): Find All Reference (click on a definition)
  - Evidence: README.md#Features
- Project Explorer - in any document click on the Project link at the bottom: Project Explorer - in any document click on the Project link at the bottom
  - Evidence: README.md#Features
- Namespace explorer - for a project view all types and members nested in namespace hierarchy: Namespace explorer - for a project view all types and members nested in namespace hierarchy
  - Evidence: README.md#Features
- Document Outline - for a document click on the button in top right to display types and members in the current file: Document Outline - for a document click on the button in top right to display types and members in the current file
  - Evidence: README.md#Features
- http://\ /i.txt for the entire solution and /AssemblyName/i.txt (for an assembly) displays source code stats, lines of code, etc: http://\ /i.txt for the entire solution and /AssemblyName/i.txt (for an assembly) displays source code stats, lines of code, etc
  - Evidence: README.md#Features
- http://\ /#EmptyArrayAllocation finds all allocations of empty arrays (this feature is one-off and hardcoded and not extensible): http://\ /#EmptyArrayAllocation finds all allocations of empty arrays (this feature is one-off and hardcoded and not extensible)
  - Evidence: README.md#Features
- Clicking on the partial keyword will display a list of all files where this type is declared: Clicking on the partial keyword will display a list of all files where this type is declared
  - Evidence: README.md#Features
- MSBuild files (.csproj etc) have hyperlinks: MSBuild files (.csproj etc) have hyperlinks
  - Evidence: README.md#Features
- TypeScript files (*.ts) are indexed if they're part of a C# project. Work underway to allow an arbitrary array of TypeScript files.: TypeScript files (*.ts) are indexed if they're part of a C# project. Work underway to allow an arbitrary array of TypeScript files.
  - Evidence: README.md#Features
- Search for GUIDs in C#/VB string literals is supported: Search for GUIDs in C#/VB string literals is supported
  - Evidence: README.md#Features

## Technology stack

- Languages: C#, TypeScript, JavaScript, CSS, HTML, Visual Basic .NET, Batchfile, Smalltalk
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/BuildLogParser/CompilerInvocation.cs, src/BuildLogParser/LogAnalyzer.cs, src/Common/AssemblyNameExtractor.cs, src/Common/AssertTraceListener.cs

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations and known issues: 1. Indexing more than one project with the same assembly name is currently unsupported. Only the first project wins. This is due to a fundamental design decision to only reference an assembly by short name. Customizers should add a means to filter "victim" projects out in their forks to pick the best single project for inclusion in the index.
- Limitations and known issues: 2. The generated website can only be hosted in the root of the domain. Making it run from a subdirectory is non-trivial and unlikely to be supported.

## Evidence and provenance

- README: https://github.com/dotnet/SourceBrowser/blob/master/README.md
- README SHA: 2e2eb18577870cfca8b7478468d812ccdd784fe7
- Manifests: none
- Sampled source files: src/BuildLogParser/CompilerInvocation.cs, src/BuildLogParser/LogAnalyzer.cs, src/Common/AssemblyNameExtractor.cs, src/Common/AssertTraceListener.cs
- Git tree state: captured
- Evidence fingerprint: b3fa0e53b8c4ad9e9bd7bef8dcf5af3b5960629cc6f1a661e700f94739b86f44

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
