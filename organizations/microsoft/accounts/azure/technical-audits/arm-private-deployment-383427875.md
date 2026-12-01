# Azure/ARM-private-deployment

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/ARM-private-deployment
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T09:09:02+00:00

## Project purpose

Previously, deploying ARM templates which contain links to additional templates required linked templates to be publicly accessible. This is because when the top level ARM template is submitted to Azure Resource Manager, the linked templates are not automatically uploaded and therefore need to pulled in at deploy time from Azure. This means they must be referenced using a URL which can be accessed from Azure (e.g. via a public GitHub repository). Azure Template Specs removes this requirement, as all required templates can be uploaded as Azure Template Specs which are then privately available within your subscription at deploy time.

## Why this project is used

This repository contains documentation and sample pipelines for creating an Azure Template Spec from an ARM template (including any linked templates) and then deploying the Azure Template Spec to build the infrastructure defined in the ARM template

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: scripts/1.rg-create.sh, scripts/2.ts-create.sh, scripts/3.deploy-ts.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/ARM-private-deployment/blob/main/README.md
- README SHA: 47bb1756a1be9dd87ed2c3c4e405b036997ee82f
- Manifests: none
- Sampled source files: scripts/1.rg-create.sh, scripts/2.ts-create.sh, scripts/3.deploy-ts.sh
- Git tree state: captured
- Evidence fingerprint: 7a3901463f0306df209bcbf4848697d3e4be242ad54e5cadf951e32fb829771e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
