# aws-samples/amazon-eks-using-cdk-typescript

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-using-cdk-typescript
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:55:01+00:00

## Project purpose

> [!NOTE] > Recommend to use the newer released EKS Blueprints for https://aws-quickstart.github.io/cdk-eks-blueprints/getting-started/

## Why this project is used

A sample project that deploys an EKS Cluster following a set of best practices with options to install additional addons.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Shell, Python, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/js-yaml, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk-lib, constructs, eslint, eslint-config-standard, eslint-plugin-import, eslint-plugin-node, eslint-plugin-prettier, eslint-plugin-promise, js-yaml, prettier, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/custom-resources/eksloggingOnEvent.py, lib/eks-cdk-js-stack.ts, lib/k8s-baseline.ts, lib/k8s-nodegroup.ts

## Setup and usage

- Quick Start: git clone https://github.com/aws-samples/amazon-eks-using-cdk-typescript.git

## Limitations and caveats

- Deploy the stack, you will be prompted for confirmation for creation of IAM and Security Group resources: cdk -c cluster_name=myfirstcluster deploy --all
- Secrets CSI Driver - Security: Deploys the Secrets CSI Driver chart version 0.1.0 with app version 0.1.0 using Helm.A full list of chart versions with app versions can be found here
- Secrets CSI Driver - Security: Requires pods to have ServiceAccount with proper permissions to get values from AWS Secrets Manager or AWS Parameter Store. Example steps in AWS Blog post, continue from step 4.
- Secrets CSI Driver - Security: Automated rotation for the driver using the rotation reconciler is turned off by default. Uncomment the below lines in secretsCsiHelmChart k8s-baseline.ts
- Secrets CSI Driver - Security: grpcSupportedProviders: 'aws',
- Secrets CSI Driver - Security: // alpha feature reconciler feature
- Secrets CSI Driver - Security: rotationPollInterval: 3600
- Secrets CSI Driver - Security: enableSecretRotation: true

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-using-cdk-typescript/blob/main/README.md
- README SHA: 1cfa6e8f1e7ac412f58d792a57461572093e6916
- Manifests: package.json
- Sampled source files: lib/custom-resources/eksloggingOnEvent.py, lib/eks-cdk-js-stack.ts, lib/k8s-baseline.ts, lib/k8s-nodegroup.ts
- Git tree state: captured
- Evidence fingerprint: c09b2c0cb3db9334bf56784f3be78365537e506485c036984bf2c3ae7ab991dc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
