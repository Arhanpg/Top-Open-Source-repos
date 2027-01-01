# microsoft/CEDAR.GitHub.Collector

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/CEDAR.GitHub.Collector
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:33:44+00:00

## Project purpose

CEDAR.GitHub.Collector is a set of Azure Functions to collect engineering metadata from GitHub. It consists of four collectors: 1. Main: the main collector processes the data coming directly from the GitHub Webhooks 2. Delta: the delta collector makes requests against the EventsTimeline API to ensure that data is not missed through the main collector 3. Onboarding: the onboarding collector collects current state of a given GitHub repository / organization 4. Traffic: the traffic collects Traffic API data

## Why this project is used

Data collection pipeline for GitHub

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

Architecture is not interpreted in evidence-only mode. Sampled source files: GitHub.Collectors.Authentication/GitHubAppAuthenticationBase.cs, GitHub.Collectors.Authentication/IGitHubAppAuthentication.cs, GitHub.Collectors.Functions/GitHubFunctions.cs, GitHub.Collectors.Functions/ServiceStartup.cs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/CEDAR.GitHub.Collector/blob/main/README.md
- README SHA: 8ccdd0b5659c9bbf32bea3cafc3b918984e560c5
- Manifests: none
- Sampled source files: GitHub.Collectors.Authentication/GitHubAppAuthenticationBase.cs, GitHub.Collectors.Authentication/IGitHubAppAuthentication.cs, GitHub.Collectors.Functions/GitHubFunctions.cs, GitHub.Collectors.Functions/ServiceStartup.cs
- Git tree state: captured
- Evidence fingerprint: f27bd599a0e6dfedbb1cad4fec249c8dff4a987162c1d6b633c72e8fb9c44a8b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
