# aws-ia/terraform-tfe-workspace-orchestrator

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/terraform-tfe-workspace-orchestrator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T01:48:05+00:00

## Project purpose

If you want to deploy a terraform module to multiple locations (different VPCs, Regions, Accounts) this module can help. In most examples we use regions as the location separator but that doesnt have to be the case. The premise is simple, create your root module in a public VCS repo then using your Terraform Cloud (TFC) Organization, create workspaces for each deployment location.

## Why this project is used

A module for deploying terraform code to Terraform Cloud Workspaces

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL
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

- Usage: To use you must have:
- Usage: 1. Terraform Cloud Organization with Admin Access
- Usage: 1. VCS repo with your HCL root module
- Usage: 1. Connect the repo to TFC (To be automated)
- Usage: Once the above is complete, simply execute this module with references for each location in a way that TFC can reference.

## Limitations and caveats

- Known Issues: Currently there is no way to wait for any workspace variable sets prior to the initial workspace creation. If the inital apply fails you can rekick them off. This will hopefully be resolved in a future release

## Evidence and provenance

- README: https://github.com/aws-ia/terraform-tfe-workspace-orchestrator/blob/main/README.md
- README SHA: 653ee00c6d37cf4220a900952f79e355c007b85b
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 314bce182c74d7e6283c533262d10a1b2f779f5162379680d2f96b8c055ba5b1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
