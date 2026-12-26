# microsoft/BatchMoveToTeams

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/BatchMoveToTeams
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:35:23+00:00

## Project purpose

This script is supposed to help large organizations to automate moving their Skype onprem users to Teams. Optimized to work up to 20 times faster on a large number of users in a batch (several thousands users and more) due to parallel processing. Eliminates most of manual work for Skype/Teams admin with auto retry logic for failed users and comprehensive reporting.

## Why this project is used

This script is supposed to help large organizations to automate moving their Skype onprem users to Teams. Optimized to work up to 20 times faster on a large number of users in a batch (several thousands users and more) due to parallel processing. Eliminates most of manual work for Skype/Teams admin with auto retry logic for failed users and comprehensive reporting.

## Core features

- **Move speed 10-20x faster due to parallel processing**: **Move speed 10-20x faster due to parallel processing**
  - Evidence: README.md#Features
- **Automatic re-try logic for failed to move users**: **Automatic re-try logic for failed to move users**
  - Evidence: README.md#Features
- **Move prerequisite checks**: **Move prerequisite checks**
  - Evidence: README.md#Features
- **Rich reporting capabilities**: **Rich reporting capabilities**
  - Evidence: README.md#Features

## Technology stack

- Languages: PowerShell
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

No setup information established.

## Limitations and caveats

- Limitations: - The script will not work with o365 MFA enforced account
- Limitations: - The script currently does not support enabling PSTN calling capabilities in Teams (through Calling Plans or Direct Routing) for moved users.

## Evidence and provenance

- README: https://github.com/microsoft/BatchMoveToTeams/blob/main/README.md
- README SHA: a73ef3403e70c43e69360c61730ae3441b5c1302
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 12d213386ceb309dd66b6d34230bd2c15baad80d4bb294fcca9019cf681dcf23

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
