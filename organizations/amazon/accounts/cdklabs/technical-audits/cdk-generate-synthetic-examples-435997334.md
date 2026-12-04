# cdklabs/cdk-generate-synthetic-examples

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/cdk-generate-synthetic-examples
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T12:48:41+00:00

## Project purpose

This tool will find all classes in the JSII assembly that don't yet have any example code associated with them, and will generate a synthetic example that shows how to instantiate the type. This is a method of last resort: we'd obviously prefer hand-written examples, but this will make sure all classes get something usable (which otherwise would not have any examples at all). It is designed to run during the build of a CDK Construct Library.

## Why this project is used

Find all classes in the JSII assembly that don't yet have any example code associated with them, and generate a synthetic example that shows how to instantiate the type.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/mixins-preview, @jsii/spec, @stylistic/eslint-plugin, @types/jest, @types/node, @types/semver, @types/yargs, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk-lib, cdklabs-projen-project-types, commit-and-tag-version, constructs, eslint, eslint-import-resolver-typescript, eslint-plugin-import, jest, jest-junit, jsii, jsii-reflect, jsii-rosetta, projen, semver, ts-jest, ts-node, typescript, yargs
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, src/assemblies.ts, src/cdk-generate-synthetic-examples.ts, src/code.ts

## Setup and usage

- Usage: Suppose you are in the base directory of your CDK construct, aws-construct.
- Usage: After a successful build, you have a .jsii file.
- Usage: cdk-generate-synthetic-examples will generate examples for types without
- Usage: doc examples and directly modify the assembly.
- Usage: As part of the command, a _generated.ts-fixture file will be added to your
- Usage: project's rosetta directory. This fixture contains the necessary imports
- Usage: that will ensure compilation when rosetta:extract is run.
- Usage: npx cdk-generate-synthetic-examples .jsii

## Limitations and caveats

- Security: See CONTRIBUTING for more

## Evidence and provenance

- README: https://github.com/cdklabs/cdk-generate-synthetic-examples/blob/main/README.md
- README SHA: 222d5c16fa96608f1ae0aa2539c6a863e8eff7fa
- Manifests: package.json
- Sampled source files: src/assemblies.ts, src/cdk-generate-synthetic-examples.ts, src/code.ts
- Git tree state: captured
- Evidence fingerprint: b25ccec27498a9e1c810c26caec3f209355eeef6f617b47cee6b9a957085619c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
