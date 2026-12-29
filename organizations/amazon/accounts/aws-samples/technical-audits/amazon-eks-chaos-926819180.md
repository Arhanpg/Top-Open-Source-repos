# aws-samples/amazon-eks-chaos

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-chaos
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T21:44:51+00:00

## Project purpose

This project shows the steps involved to implement the solution architecture explained in this AWS blog: Running chaos experiments on microservices in Amazon EKS using AWS Fault Injection Simulator with ChaosMesh and LitmusChaos

## Why this project is used

This project shows the steps involved to implement the solution architecture explained in this AWS blog: Running chaos experiments on microservices in Amazon EKS using AWS Fault Injection Simulator with ChaosMesh and LitmusChaos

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

- 3.3 - Verify the installations: kubectl get pods --namespace chaos-mesh -l app.kubernetes.io/instance=chaos-mesh
- 3.3 - Verify the installations: chaos-controller-manager-86fd989fd-4qsnt 1/1 Running 0 54s
- 3.3 - Verify the installations: chaos-controller-manager-86fd989fd-vgls5 1/1 Running 0 54s
- 3.3 - Verify the installations: chaos-controller-manager-86fd989fd-zjf9p 1/1 Running 0 54s
- 3.3 - Verify the installations: chaos-daemon-nrnl5 1/1 Running 0 54s
- 3.3 - Verify the installations: chaos-daemon-x2r4j 1/1 Running 0 54s
- 3.3 - Verify the installations: chaos-dashboard-54c7d9d-2jfxt 1/1 Running 0 54s
- 3.3 - Verify the installations: chaos-dns-server-66d757d748-76j9g 1/1 Running 0 54s

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-chaos/blob/main/README.md
- README SHA: 650de812f7a9957065a9319741f8e61279be1fc2
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: f2f43655ff425cc4f983a25a75e3e34c1de8e39526394e5dff60bb0d1e645fb8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
