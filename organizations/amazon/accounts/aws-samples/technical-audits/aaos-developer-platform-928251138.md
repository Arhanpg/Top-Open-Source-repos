# aws-samples/aaos-developer-platform

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/aaos-developer-platform
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-10T13:03:22+00:00

## Project purpose

This project aims to provide a solution to build, run and test Android Automotive OS in the Cloud. The project relies on Android Cuttlefish Device to run virtual Android devices. The devices run in a Kubernetes cluster using Karpenter to provide the underlying infrastructure.

## Why this project is used

This project aims to provide a solution to build, run and test Android Automotive OS in the Cloud. The project relies on Android Cuttlefish Device to run virtual Android devices. The devices run in a Kubernetes cluster using Karpenter to provide the underlying infrastructure.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ci-images/base-cuttlefish/loop.sh, deploy.sh

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: This code is provided as a Proof of Concept, some work should be done before deploying it to a production environment. You can use tools like Checkov to harden the code before running it in production.
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/aaos-developer-platform/blob/main/README.md
- README SHA: fb228a04bd007b4a83010992c545ac76ac16a26e
- Manifests: ci-images/aws-cli-kubectl-adb/Dockerfile, ci-images/base-cuttlefish/Dockerfile, ci-images/target-cuttlefish/Dockerfile
- Sampled source files: ci-images/base-cuttlefish/loop.sh, deploy.sh
- Git tree state: captured
- Evidence fingerprint: cae6d06e5a76b87a18b6f10abb4056a815832fc517b36bcc76208204cda684ef

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
