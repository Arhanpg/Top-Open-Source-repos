# apple/pcc-vre-pir-service

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/pcc-vre-pir-service
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:27:18+00:00

## Project purpose

A test server for exercising Private Information Retrieval (PIR) and Visual Lookup (VLU) inside the Private Cloud Compute (PCC) Virtual Research Environment (VRE).

## Why this project is used

A test server for exercising Private Information Retrieval (PIR) and Visual Lookup (VLU) inside the Private Cloud Compute (PCC) Virtual Research Environment (VRE)

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Swift, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Package.swift, Sources/vrepir/process/ByteCount.swift, Sources/vrepir/process/Clustering.swift, Sources/vrepir/process/Codebook.swift

## Setup and usage

- Getting started: The following walks through building a VLU index, deploying it to a VRE
- Getting started: instance, and issuing a request.
- Getting started: First, put pccvre on your path:
- Getting started: echo "/System/Library/SecurityResearch/usr/bin" | sudo tee /etc/paths.d/20-vre
- Getting started: Second, make sure that you agree to the license, which can be done by running pccvre using sudo.
- Getting started: On first launch it will display the license.
- Getting started: This service needs two releases from the transparency log: a **PCC Agent**
- Getting started: release for the pcc-agent instance, and a **PCC Agent Worker** release for

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/apple/pcc-vre-pir-service/blob/main/README.md
- README SHA: 07a6918852ef93c0a8ea288ed0a3032c97d5c220
- Manifests: none
- Sampled source files: Package.swift, Sources/vrepir/process/ByteCount.swift, Sources/vrepir/process/Clustering.swift, Sources/vrepir/process/Codebook.swift
- Git tree state: captured
- Evidence fingerprint: 1feabca1bcd58584b00e69f7306f94c9ef376244d59702f702f5bd0405946465

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
