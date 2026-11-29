# amazon-archives/aws-app-defined-permissions-demo

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-app-defined-permissions-demo
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-29T14:58:36+00:00

## Project purpose

When you develop applications using Amazon Cognito you can grant end users direct access to AWS resources using temporary credentials based on their group membership. This is a great mechanism to reduce server load, simplify applications, maintain security and deliver solutions quickly. However there are scenarios when a customer may not know the permissions a user is entitled to before hand. A SaaS company for example would like to delegate the security control for resources to their customers.

## Why this project is used

Demonstrates how to create fully application-defined, dynamic and bespoke access controls to AWS resources at scale with Amazon Cognito

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @babel/runtime, amazon-cognito-identity-js, async, aws-api-gateway-client, aws-iot-device-sdk, aws-sdk
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cloudformation/deploy.sh, iot/download-root-cert.sh, lambda-functions/generate-policy.py, lambda-functions/subscribe-topic.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-app-defined-permissions-demo/blob/master/README.md
- README SHA: 13d2cf95967d3f4791adcc9d5a0900a9a2dac662
- Manifests: scripts/package.json
- Sampled source files: cloudformation/deploy.sh, iot/download-root-cert.sh, lambda-functions/generate-policy.py, lambda-functions/subscribe-topic.py
- Git tree state: captured
- Evidence fingerprint: bbceb9c34717d708c2dfe5055d131364f44c6cc023a68e292aea58fbc1f63c55

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
