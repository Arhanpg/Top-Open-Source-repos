# cdklabs/cdk-cloudformation

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/cdk-cloudformation
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T09:12:39+00:00

## Project purpose

> Maturity: this project is currently in alpha. This means that breaking changes > may occur.

## Why this project is used

> Maturity: this project is currently in alpha. This means that breaking changes > may occur.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @stylistic/eslint-plugin, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk-github-oidc, aws-cdk-lib, aws-sdk, case, cdk-import, cdklabs-projen-project-types, commit-and-tag-version, constructs, eslint, eslint-import-resolver-typescript, eslint-plugin-import, jest, jest-junit, jsii, jsii-pacmak, jsii-rosetta, projen, ts-jest, tsx, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/@cdk-cloudformation/alexa-ask-skill/src/index.ts, packages/@cdk-cloudformation/aqua-enterprise-enforcer/src/index.ts, packages/@cdk-cloudformation/aqua-enterprise-kubeenforcer/src/index.ts, packages/@cdk-cloudformation/aqua-enterprise-scanner/src/index.ts

## Setup and usage

- Usage: Every public extension (module/resource) in the AWS CloudFormation Registry is
- Usage: available in a separate code library in all AWS CDK supported languages. Each
- Usage: library includes generated constructs and data types based on the extension's
- Usage: For example, to use the TF::Random::String type in TypeScript:
- Usage: npm install @cdk-cloudformation/tf-random-string
- Usage: Import the construct to your code and add it to your app like any other
- Usage: import { CfnString } from '@cdk-cloudformation/tf-random-string';
- Usage: new CfnString(this, 'MyString', {

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/cdklabs/cdk-cloudformation/blob/main/README.md
- README SHA: 72e0a72617dea1715f7dfd878f5ff3313c8721a3
- Manifests: package.json, packages/@cdk-cloudformation/alexa-ask-skill/package.json, packages/@cdk-cloudformation/aqua-enterprise-enforcer/package.json, packages/@cdk-cloudformation/aqua-enterprise-kubeenforcer/package.json, packages/@cdk-cloudformation/aqua-enterprise-scanner/package.json, packages/@cdk-cloudformation/aqua-enterprise-server/package.json
- Sampled source files: packages/@cdk-cloudformation/alexa-ask-skill/src/index.ts, packages/@cdk-cloudformation/aqua-enterprise-enforcer/src/index.ts, packages/@cdk-cloudformation/aqua-enterprise-kubeenforcer/src/index.ts, packages/@cdk-cloudformation/aqua-enterprise-scanner/src/index.ts
- Git tree state: captured
- Evidence fingerprint: 5bb6e4d80e70c40cbabfb4b4b9355a75d2ef410234b7e5f67dc378923ef1aaeb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
