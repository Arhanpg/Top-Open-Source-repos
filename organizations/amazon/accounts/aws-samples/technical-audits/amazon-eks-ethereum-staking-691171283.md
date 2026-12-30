# aws-samples/amazon-eks-ethereum-staking

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-ethereum-staking
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:46:11+00:00

## Project purpose

This repository contains a CDK template for deploying an Ethereum execution client, such as Geth or Erigon, and an Ethereum consensus client, such as Lighthouse or Prysm, on an EKS cluster across a configurable set of Availability Zones. This repository also demonstrates how to deploy a Prometheus metrics server and provision a Grafana dashboard with Amazon Managed Service for Grafana.

## Why this project is used

Ethereum staking solution with Amazon EKS and Amazon Managed Prometheus and Grafana

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Python, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/lambda-layer-kubectl-v25, @types/js-yaml, @types/node, @types/prettier, @typescript-eslint/eslint-plugin, aws-cdk-lib, cdk-nag, cdk8s-plus-25, constructs, eslint, eslint-config-prettier, js-yaml, prettier, ts-node
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: bin/app.ts, lib/custom-resources/eksloggingOnEvent.py, lib/eks.ts, lib/k8s-baseline.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-ethereum-staking/blob/main/README.md
- README SHA: 7e1053b27e1eaa39ee46f5bf3b628926a666f28a
- Manifests: package.json
- Sampled source files: bin/app.ts, lib/custom-resources/eksloggingOnEvent.py, lib/eks.ts, lib/k8s-baseline.ts
- Git tree state: captured
- Evidence fingerprint: 2fb5c4a1367d28573d11bf3ffcbd64b89550103b9dadc993c53a1f8bc4a7281d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
