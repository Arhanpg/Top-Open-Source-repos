# amazon-archives/samljs-serverless-sample

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/samljs-serverless-sample
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T01:41:10+00:00

## Project purpose

This repository contains sample code and SAM templates for performing SAML AuthN/AuthZ flows to access AWS services from a user-facing application. The sample applications are written in JavaScript with minimal UI or extras in order to act as a tutorial for getting credentials and calling API Gateway endpoints protected by AWS_IAM. This can be extended for use against other AWS Service through IAM roles and other client application such as Native apps.

## Why this project is used

Sample Lambda code, CloudFormation, SAM templates and Client website for performing SAML auth flows for AWS access in user applications

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: libxmljs, njwt
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Scenario1/lambda/redirect/index.js, Scenario2/lambda/GenerateKey/index.js, Scenario1/website/configs.js, Scenario2/lambda/CustomAuth/CustomAuth.js

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/samljs-serverless-sample/blob/master/README.md
- README SHA: 75def6123d30ec524c02b48d330a98ce7b77f99f
- Manifests: Scenario2/lambda/CustomAuth/package.json, Scenario2/lambda/ProcessSAML/package.json
- Sampled source files: Scenario1/lambda/redirect/index.js, Scenario2/lambda/GenerateKey/index.js, Scenario1/website/configs.js, Scenario2/lambda/CustomAuth/CustomAuth.js
- Git tree state: captured
- Evidence fingerprint: 6fe23f66593368ae40dd2eda197cf9495e66bf0e96e6701244d1d903d97d31d5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
