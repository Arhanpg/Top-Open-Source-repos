# cdklabs/cdk-patched-schema-generator

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/cdk-patched-schema-generator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-11T11:14:51+00:00

## Project purpose

This GitHub action pulls in the latest changes from @aws-cdk/aws-service-spec and generates that schema that cdk-from-cfn needs to a CloudFormation template into CDK a App. The action will create two files: cdk-resources.json and cdk-types.json at the output path provided in the configuration file.

## Why this project is used

This GitHub action pulls in the latest changes from @aws-cdk/aws-service-spec and generates that schema that cdk-from-cfn needs to a CloudFormation template into CDK a App. The action will create two files: cdk-resources.json and cdk-types.json at the output path provided in the configuration file.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @actions/core, @actions/github, @aws-cdk/aws-service-spec, @aws-cdk/service-spec-types, @cdklabs/typewriter, @octokit/graphql, @octokit/rest, @types/fs-extra, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vercel/ncc, commit-and-tag-version, constructs, eslint, eslint-config-prettier, eslint-import-resolver-typescript, eslint-plugin-import, eslint-plugin-prettier, fs-extra, jest, jest-junit, prettier, projen, projen-github-action-typescript, ts-jest, tsx, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, src/common.ts, src/database.ts, src/property-types.ts

## Setup and usage

- Usage: Configure an action that runs one per day:
- Usage: # Cron format: minute hour day month day-of-the-week
- Usage: runs-on: ubuntu-latest
- Usage: - uses: actions/checkout@v4
- Usage: - uses: actions/setup-node@v4
- Usage: - uses: cdklabs/cdk-patched-schema-generator@main

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/cdklabs/cdk-patched-schema-generator/blob/main/README.md
- README SHA: 910672ef0e21980a120051cbd0d7e434dfd49c5c
- Manifests: package.json
- Sampled source files: src/index.ts, src/common.ts, src/database.ts, src/property-types.ts
- Git tree state: captured
- Evidence fingerprint: 877b2ebdd004d4252d74f597e37a740fe89c91893aef4b97db37db30de4f1ee3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
