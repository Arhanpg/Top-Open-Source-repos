# aws/eks-distro-build-tooling

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/eks-distro-build-tooling
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:16:52+00:00

## Project purpose

This repository contains tooling used to build the [EKS Distro](https://distro.eks.amazonaws.com), and all the projects contained in https://github.com/aws/eks-distro.

## Why this project is used

This repository contains tooling used to build the EKS Distro, and all the projects contained in https://github.com/aws/eks-distro.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile, JavaScript, Dockerfile, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: async-retry, csv-parse, follow-redirects, glob, glob-promise, node-html-parser
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: tools/eksDistroBuildToolingOpsTools/cmd/consumerUpdater/main.go, tools/eksDistroBuildToolingOpsTools/cmd/eksDistroOpsProwPlugin/main.go, tools/minimalImageBuildTool/cmd/main.go, eks-distro-base/iptables-wrappers/main.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: If you discover a potential security issue in this project, or think you may
- Security: have discovered a security issue, we ask that you notify AWS Security via our
- Security: [vulnerability reporting
- Security: page](http://aws.amazon.com/security/vulnerability-reporting/). Please do
- Security: **not** create a public GitHub issue.

## Evidence and provenance

- README: https://github.com/aws/eks-distro-build-tooling/blob/main/README.md
- README SHA: 9d2b7a5fc51126eb490c6849bdf014840b34a525
- Manifests: Makefile, builder-base/Dockerfile, builder-base/Makefile, eks-distro-base/Makefile, generate-attribution/package.json, helm-charts/Makefile
- Sampled source files: tools/eksDistroBuildToolingOpsTools/cmd/consumerUpdater/main.go, tools/eksDistroBuildToolingOpsTools/cmd/eksDistroOpsProwPlugin/main.go, tools/minimalImageBuildTool/cmd/main.go, eks-distro-base/iptables-wrappers/main.go
- Git tree state: captured
- Evidence fingerprint: 3614518adb7f81ed5f69d729421150604e9668fac0d9a1cf8fcf2d1c2528f272

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
