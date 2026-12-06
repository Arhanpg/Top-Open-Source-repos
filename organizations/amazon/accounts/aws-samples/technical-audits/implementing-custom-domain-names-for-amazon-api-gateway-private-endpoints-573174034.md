# aws-samples/Implementing-custom-domain-names-for-Amazon-API-Gateway-private-endpoints

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/Implementing-custom-domain-names-for-Amazon-API-Gateway-private-endpoints
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T02:15:37+00:00

## Project purpose

Amazon API Gateway enables developers to create private REST APIs that can only be accessed from a Virtual Private Cloud (VPC). Traffic to the private API is transmitted over secure connections and stays within the AWS network, protecting it from the public internet. This makes private API Gateway endpoints suitable for publishing internal APIs, such as those used by microservices and data APIs.

## Why this project is used

Amazon API Gateway enables developers to create private REST APIs that can only be accessed from a Virtual Private Cloud (VPC). Traffic to the private API is transmitted over secure connections and stays within the AWS network, protecting it from the public internet. This makes private API Gateway endpoints suitable for publishing internal APIs, such as those used by microservices and data APIs.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, HCL, Shell, JavaScript, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-ec2, @aws-sdk/client-route-53, @types/args, @types/aws-lambda, @types/extract-domain, @types/jest, @types/js-yaml, @types/node, @types/prettier, @types/string-hash, @typescript-eslint/eslint-plugin, aws-cdk, aws-cdk-lib, aws-lambda, cdk-nag, constructs, esbuild, eslint, eslint-config-prettier, eslint-config-standard-with-typescript, eslint-plugin-import, eslint-plugin-n, eslint-plugin-prettier, eslint-plugin-promise, extract-domain, js-yaml, npx, parse-domain, prettier, source-map-support, string-hash, ts-command-line-args, ts-node, typescript
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cdk/lib/CRExistResourceCheck.ts, cdk/lib/CRGetVPCEndpointDNS.ts, cdk/lib/FargateService.ts, cdk/lib/Networking.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Security Groups: | Security Group | Ingress/Egress | Source/Destination | Protocol | Port |
- Security Groups: |:-:|:-:|:-:|:-:|:-:|
- Security Groups: | ALB[^alb] | Ingress | 0.0.0.0/0 | TCP | 443 |
- Security Groups: | ALB[^alb] | Egress | Fargate Security Group | TCP | 443 |
- Security Groups: | Fargate | Ingress | ELB Security Group **or** VIPC CIDR[^elb] | TCP | 443 |
- Security Groups: | Fargate | Egress | VPC Endpoint Security Group | TCP | 443 |
- Security Groups: | Fargate | Egress | AWS Managed S3 Prefix List | TCP | 443 |
- Security Groups: | VPC Endpoint | Ingress | VPC CIDR | TCP | 443 |

## Evidence and provenance

- README: https://github.com/aws-samples/Implementing-custom-domain-names-for-Amazon-API-Gateway-private-endpoints/blob/main/README.md
- README SHA: 5d32967b78db0ec57127fb8c375ac29ca1c8d042
- Manifests: cdk/package.json, cdk/image/Dockerfile, terraform/docker/Dockerfile
- Sampled source files: cdk/lib/CRExistResourceCheck.ts, cdk/lib/CRGetVPCEndpointDNS.ts, cdk/lib/FargateService.ts, cdk/lib/Networking.ts
- Git tree state: captured
- Evidence fingerprint: 0b032a494efbb79f8563b722b37bb93d7d2286b86abecf9f5efc5b1a071e901e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
