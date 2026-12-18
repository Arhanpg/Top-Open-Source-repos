# aws-samples/alb-headless-authentication-client

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/alb-headless-authentication-client
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T00:02:02+00:00

## Project purpose

This code implement a process using Lambda function and headless browsers to automatically login OIDC IdP, retrieve cookies and invoke API. You can use CDK to build AWS Resources and python code for Lambda function.

## Why this project is used

AWS Application Load Balancer headless authentication client

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, Dockerfile, Shell, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, requests, selenium, source-map-support, ts-jest, ts-node, typescript
- Build/package tools: Docker build configuration, npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: dockerfile/app.py, lib/alb-authentication-client-stack.ts, bin/alb-authentication-client.ts, dockerfile/install-browser.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/alb-headless-authentication-client/blob/main/README.md
- README SHA: e2aa6b060f7e5f5280a55b039eb683e0ff551267
- Manifests: package.json, dockerfile/Dockerfile, dockerfile/requirements.txt
- Sampled source files: dockerfile/app.py, lib/alb-authentication-client-stack.ts, bin/alb-authentication-client.ts, dockerfile/install-browser.sh
- Git tree state: captured
- Evidence fingerprint: 6a12782522f7c2cfab090f5a9655cff6a00c84fff00119db59c52d2635b431a6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
