# Azure/action-release-workflows

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/action-release-workflows
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:05:50+00:00

## Project purpose

Reusable GitHub Actions workflows for automated releases. Includes AI-powered version classification, signed commits, changelog generation, and release PR creation.

## Why this project is used

github action release workflows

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

- Usage: Manual Dispatch: Trigger from the Actions tab or via CLI:
- Usage: Reusable Workflow: Call from your repository's workflow:
- Usage: Reusable Workflow: name: Release Proposal
- Usage: Reusable Workflow: description: 'Version bump type'
- Usage: Reusable Workflow: description: 'Path to CHANGELOG.md'
- Usage: Reusable Workflow: default: './CHANGELOG.md'
- Usage: Reusable Workflow: uses: Azure/action-release-workflows/.github/workflows/release-proposal.yaml@main
- Usage: Reusable Workflow: version_type: ${{ inputs.version_type || '' }}

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/action-release-workflows/blob/main/README.md
- README SHA: 1bfa55b4c74ecbb2d7c211a8b664de61bf25d1fe
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 4865cb9395181492641b4a89df7103f7905e09565ee28e74aac14b11cc788c06

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
