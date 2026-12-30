# aws-samples/amazon-eks-gmsa-admission-webhook-autoinstall

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-gmsa-admission-webhook-autoinstall
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:53:30+00:00

## Project purpose

Currently, Amazon EKS does not support "kubernetes.io/kubelet-serving" certificates for non-node objects. As a result the gMSA scripts for gMSA admission-webhook version 0.4.0 and 0.5.0 installation are not compatible for deployment in Amazon EKS.

## Why this project is used

Currently, Amazon EKS does not support "kubernetes.io/kubelet-serving" certificates for non-node objects. As a result the gMSA scripts for gMSA admission-webhook version 0.4.0 and 0.5.0 installation are not compatible for deployment in Amazon EKS.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: AL2-dependency-installation.sh, installation.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-gmsa-admission-webhook-autoinstall/blob/main/README.md
- README SHA: 9c8924a314e6b50e86c601a305b2cfec47c20b0b
- Manifests: none
- Sampled source files: AL2-dependency-installation.sh, installation.sh
- Git tree state: captured
- Evidence fingerprint: f53daea9006cece52d87f31e8c92e9d429fa966534b45add589ef6a4ca52c5ee

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
