# cdklabs/cdklabs-projen-project-types

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/cdklabs-projen-project-types
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T02:19:29+00:00

## Project purpose

This repository stores custom project types extended from projen with cdklabs defaults baked in. This is meant to serve as a hook for continuous management of all repos we own. With cdklabs projen types, we can add new configuration as they come up and have it propagate to all repositories using the type.

## Why this project is used

Internal projen project types used by the CDK team. No support offered, use at your own risk.

## Core features

- cdklabsPublishingDefaults: cdklabsPublishingDefaults
  - Evidence: README.md#Features
- releasableCommits: releasableCommits
  - Evidence: README.md#Features
- Workspace commands: projen build|compile|package|test|upgrade\: Workspace commands: projen build|compile|package|test|upgrade\
  - Evidence: README.md#Features
- Workspace run: projen run \: Workspace run: projen run \
  - Evidence: README.md#Features
- Automatic dependency installation\: Automatic dependency installation\
  - Evidence: README.md#Features
- projen at any level\: projen at any level\
  - Evidence: README.md#Features
- vscodeWorkspace: boolean\: vscodeWorkspace: boolean\
  - Evidence: README.md#Features

## Technology stack

- Languages: TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @jsii/spec, @stylistic/eslint-plugin, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, commit-and-tag-version, constructs, eslint, eslint-import-resolver-typescript, eslint-plugin-import, jest, jest-junit, jsii, jsii-diff, jsii-docgen, jsii-pacmak, jsii-reflect, jsii-rosetta, projen, ts-jest, ts-node, typescript, yaml
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, src/yarn/index.ts, src/cdk-common-options.ts, src/cdk-construct-library-options.ts

## Setup and usage

- Usage: From the command line:
- Usage: npx projen new --from cdklabs-projen-project-types cdklabs-construct-lib
- Usage: this.cdklabs.addPreApprovedRepo({
- Usage: owner: 'conroyka@amazon.com',
- Usage: projectType: ProjectType.CDKLABS_MANAGED_CONSTRUCT_LIB,
- Usage: npx projen new --from cdklabs-projen-project-types cdklabs-ts-proj
- Usage: this.cdklabs.addPreApprovedRepo({
- Usage: owner: 'conroyka@amazon.com',

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/cdklabs/cdklabs-projen-project-types/blob/main/README.md
- README SHA: 0bfcbda95afa0feb03981cee11a4e464d2a1bb15
- Manifests: package.json
- Sampled source files: src/index.ts, src/yarn/index.ts, src/cdk-common-options.ts, src/cdk-construct-library-options.ts
- Git tree state: captured
- Evidence fingerprint: 914582dc88f5ca73ed13df976269d9cf586308fd2a0dd0bc7b39c92c56148225

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
