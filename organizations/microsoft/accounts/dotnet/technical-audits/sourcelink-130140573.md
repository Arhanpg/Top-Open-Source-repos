# dotnet/sourcelink

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/sourcelink
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:34:09+00:00

## Project purpose

Source Link is a language- and source-control agnostic system for providing first-class source debugging experiences for binaries. The goal of the project is to enable anyone building NuGet libraries to provide source debugging for their users with almost no effort. Microsoft libraries, such as .NET Core and Roslyn have enabled Source Link. Source Link is supported by Microsoft.

## Why this project is used

Source Link enables a great source debugging experience for your users, by adding source control metadata to your built assets

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, Shell, PowerShell, Python, CMake, Batchfile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Common/AzureDevOps/AzureDevOpsUrlParser.cs, src/Common/GitProvider/GetSourceLinkUrlGitTask.cs, src/Common/GitProvider/TranslateRepositoryUrlGitTask.cs, src/Common/Utilities/GitUtilities.cs

## Setup and usage

No setup information established.

## Limitations and caveats

- Known issues: - Issue when building WPF projects with embedding sources on and BaseIntermediateOutputPath not a subdirectory of the project directory: https://github.com/dotnet/sourcelink/issues/492

## Evidence and provenance

- README: https://github.com/dotnet/sourcelink/blob/main/README.md
- README SHA: fe8c7f00d8e507596ff2a2494701d56626dbfbcd
- Manifests: .devcontainer/Dockerfile
- Sampled source files: src/Common/AzureDevOps/AzureDevOpsUrlParser.cs, src/Common/GitProvider/GetSourceLinkUrlGitTask.cs, src/Common/GitProvider/TranslateRepositoryUrlGitTask.cs, src/Common/Utilities/GitUtilities.cs
- Git tree state: captured
- Evidence fingerprint: d48b7d90a7e41b604dd533ac75be0ac0ae67fd62a80093ec4c09a3e2c3c981cd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
