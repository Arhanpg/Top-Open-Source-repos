# Azure/Guest-Configuration-Extension

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Guest-Configuration-Extension
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:23:46+00:00

## Project purpose

The Guest Configuration Extension for Linux configures the Guest Configuration Agent on VMs. Together, they allow a customer to run In-Guest Policy on their VMs, which gives the customer the ability to monitor their system and security policies on their machines. In-Guest Policy for Linux currently uses policies found on Chef InSpec.

## Why this project is used

Azure Guest Configuration Virtual Machine Extension for Linux

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Dockerfile, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main/main.go, pkg/seqnum/seqnum.go, pkg/seqnum/seqnum_test.go, integration-test/testdata/GC/disable.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/Guest-Configuration-Extension/blob/master/README.md
- README SHA: 97169d3181e59ef70fcec417c42c8b3d0f709e68
- Manifests: Makefile
- Sampled source files: main/main.go, pkg/seqnum/seqnum.go, pkg/seqnum/seqnum_test.go, integration-test/testdata/GC/disable.sh
- Git tree state: captured
- Evidence fingerprint: 8a99b0fa38fad32c75f2627f02a197aa08ed442c69625f8447896f2643b5df4b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
