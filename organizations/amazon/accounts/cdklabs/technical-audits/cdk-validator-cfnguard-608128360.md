# cdklabs/cdk-validator-cfnguard

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/cdk-validator-cfnguard
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T02:01:45+00:00

## Project purpose

---

## Why this project is used

---

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @octokit/rest, @octokit/types, @stylistic/eslint-plugin, @types/fs-extra, @types/jest, @types/klaw, @types/mock-fs, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk-lib, cdklabs-projen-project-types, commit-and-tag-version, constructs, eslint, eslint-import-resolver-typescript, eslint-plugin-import, fs-extra, jest, jest-junit, jsii, jsii-diff, jsii-docgen, jsii-pacmak, jsii-rosetta, klaw, mock-fs, projen, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, projenrc/index.ts, src/check.ts, src/plugin.ts

## Setup and usage

- Usage: To use this plugin in your CDK application add it to the CDK App.
- Usage: policyValidationBeta1: [
- Usage: new CfnGuardValidator(),
- Usage: By default the CfnGuardValidator plugin comes with the [Control Tower
- Usage: controls](https://docs.aws.amazon.com/controltower/latest/userguide/proactive-controls.html)
- Usage: enabled. In order to disable these rules you can use the
- Usage: controlTowerRulesEnabled: false property.
- Usage: new CfnGuardValidator({

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/cdklabs/cdk-validator-cfnguard/blob/main/README.md
- README SHA: 08f29621748dd36393da471dadac2980fa5c1b1d
- Manifests: package.json
- Sampled source files: src/index.ts, projenrc/index.ts, src/check.ts, src/plugin.ts
- Git tree state: captured
- Evidence fingerprint: 48c3de9e5a067b57032b6b3d910411e8b26ce46a5952aea1f7956cd46bc0a3e4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
