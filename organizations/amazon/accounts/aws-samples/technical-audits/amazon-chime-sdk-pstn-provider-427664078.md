# aws-samples/amazon-chime-sdk-pstn-provider

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-chime-sdk-pstn-provider
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:36:51+00:00

## Project purpose

This approach has been deprecated by a much more elegant and proper approach: a proper CDK construct for Amazon Chime SDK resources.. Instead of this template, use a standard CDK repo and just 'yarn add cdk-chime-resources' (or pip install cdk-chime-resources).

## Why this project is used

This approach has been deprecated by a much more elegant and proper approach: a proper CDK construct for Amazon Chime SDK resources.. Instead of this template, use a standard CDK repo and just 'yarn add cdk-chime-resources' (or pip install cdk-chime-resources).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-chime, @aws-sdk/client-cloudformation, @aws-sdk/client-lambda, @aws-sdk/types, @types/aws-lambda, @types/node, aws-sdk, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: index.ts

## Setup and usage

- Usage: Clone this repo parallel to the your Chime SDK Application folder. For example, if you were to build the cannonical example
- Usage: you would do the following:
- Usage: git clone git@github.com:aws-samples/amazon-chime-sdk-pstn-cdk.git
- Usage: git clone git@github.com:aws-samples/amazon-chime-sdk-pstn-provider.git
- Usage: You should have a folder structure that looks something like this:
- Usage: ├── amazon-chime-sdk-pstn-cdk
- Usage: └── amazon-chime-sdk-pstn-provider
- Usage: You do not need to edit ANYTHING in the CRP folder in order to use it. You just need to have it present. All configuration and interaction with the CRP will be through

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-chime-sdk-pstn-provider/blob/main/README.md
- README SHA: 535874e06d208712f99e3654501ea88cdd002205
- Manifests: Makefile, package.json
- Sampled source files: index.ts
- Git tree state: captured
- Evidence fingerprint: 208408cef3efbf36d8b5bb3cc57e9ff70c154f53944d81442261e1d543e6cffc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
