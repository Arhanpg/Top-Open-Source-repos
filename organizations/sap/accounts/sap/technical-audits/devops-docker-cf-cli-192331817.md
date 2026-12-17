# SAP/devops-docker-cf-cli

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/devops-docker-cf-cli
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:29:41+00:00

## Project purpose

This _Dockerfile_ can be used in _Continuous Delivery_ (CD) pipelines for SAP development projects. The image is optimized for use with project "Piper" on Jenkins. Docker containers simplify your CD tool setup, encapsulating tools and environments that are required to execute pipeline steps.

## Why this project is used

Dockerfile for the Cloud Foundry command line client that can be used in Continuous Delivery pipelines for SAP development projects with project "Piper" or any other CD tool.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Usage: Recommended usage of this image is via cloudFoundryDeploy pipeline step.
- Usage: For using the cf tool via this image, it can be invoked like in this command
- Usage: docker run ppiper/cf-cli cf --help

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP/devops-docker-cf-cli/blob/master/README.md
- README SHA: f3a0c4d00c19e5d915bb535e4756d5ff1e1b2fed
- Manifests: Dockerfile
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: ff63b7a8179acb8418e3dfc920553f1f39a7033d8964c884447434251ccbe8ed

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
