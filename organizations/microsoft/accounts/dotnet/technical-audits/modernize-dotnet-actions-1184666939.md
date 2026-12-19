# dotnet/modernize-dotnet-actions

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/modernize-dotnet-actions
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:14:21+00:00

## Project purpose

A GitHub Action that prepares the GitHub Copilot Coding Agent development environment with the tools and SDKs it needs to build, test, and modernize .NET projects.

## Why this project is used

Github Action to help prepare the GitHub Copilot Coding Agent development environment for using the modernize-dotnet agent.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Usage: Add this action as a step inside your repository's copilot-setup-steps.yml workflow:
- Usage: name: "Copilot Setup Steps"
- Usage: - .github/workflows/copilot-setup-steps.yml
- Usage: runs-on: ubuntu-latest
- Usage: - uses: dotnet/modernize-dotnet-actions@main

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/dotnet/modernize-dotnet-actions/blob/main/README.md
- README SHA: 6119787d260ec0315acb029589ccaa2b86db2a27
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: f5d020e43242741da8cb443ca49d65a792a6c7da5b8e17e679a5ae8e47ac7da0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
