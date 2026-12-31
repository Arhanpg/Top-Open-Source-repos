# aws-samples/amazon-eks-video-encoding-density

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-video-encoding-density
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:56:17+00:00

## Project purpose

This example shows how to configure an Amazon EKS cluster using time-sliced GPUs. This example uses Bottlerocket for the container operating system, Karpenter for autoscaling and deploys an ffmpeg workload to test encoding density on various GPU instances. The workload is packaged using a multi-arch container image so that it can be deployed on different CPU processor architectures.

## Why this project is used

This example shows how to configure an Amazon EKS cluster using time-sliced GPUs. This example uses Bottlerocket for the container operating system, Karpenter for autoscaling and deploys an ffmpeg workload to test encoding density on various GPU instances. The workload is packaged using a multi-arch container image so that it can be deployed on different CPU processor architectures.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ffmpegwrapper.sh

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-video-encoding-density/blob/main/README.md
- README SHA: c6bf60430a0a9ec9ff9eea17f3261b8bbd5e1945
- Manifests: Dockerfile
- Sampled source files: ffmpegwrapper.sh
- Git tree state: captured
- Evidence fingerprint: 3c65372a9088597e10d59254ce2b203efe83a23cd9c366bc52b0329dd7a6dbd5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
