# microsoft/ApplicationInspector-Action

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/ApplicationInspector-Action
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:30:18+00:00

## Project purpose

Microsoft Application Inspector is a software source code characterization tool that helps **identify coding features of first or third party software components** based on well-known library/API calls and is helpful in security and non-security use cases. It uses hundreds of rules and regex patterns to surface interesting characteristics of source code to aid in determining **what the software is** or **what it does** and received industry attention as a new and valuable contribution to OSS on [ZDNet](https://www.zdnet.com/article/microsoft-application-inspector-is-now-open-source-so-use-it-to-test-code-security/ ), SecurityWeek, CSOOnline, Linux.com/news, [HelpNetSecurity](https://www.helpnetsecurity.com/2020/01/17/microsoft-application-inspector/ ), Twitter and more and was first featured on Microsoft.com.

## Why this project is used

The GitHub Action for Microsoft Application Inspector

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: entrypoint.sh

## Setup and usage

- Usage: Add ApplicationInspector to your GitHub Actions pipeline like below to scan the repository root and output to AppInspectorResults.json in the repository root.
- Usage: - uses: actions/checkout@v2
- Usage: - uses: microsoft/ApplicationInspector-Action@v1
- Usage: - uses: actions/upload-artifact@v2
- Usage: name: AppInspectorResults
- Usage: path: AppInspectorResults.json
- Usage: A common use case is to run Application Inspector in tags only mode
- Usage: - uses: microsoft/ApplicationInspector-Action@v1

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/ApplicationInspector-Action/blob/main/README.md
- README SHA: b74542e6b98449fccc20c9e7c06dcdbde7a85b93
- Manifests: Dockerfile
- Sampled source files: entrypoint.sh
- Git tree state: captured
- Evidence fingerprint: 9aff396166480b58b0806f63559ad8bc4d9bb47c414a2847a270304caa8963e6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
