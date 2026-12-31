# awslabs/constructs-for-quicksight

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/constructs-for-quicksight
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:57:46+00:00

## Project purpose

Amazon QuickSight dashboards, analyses, datasets, themes and topics are nested JSON documents. This repository is a library for authoring them as code: typed builders over the CloudFormation AWS::QuickSight::* definition model, a calculated-field expression DSL with type inference, DataPrep v2 and v3 step chains with an offline simulator, a rule engine that checks definitions before deploy, and adapters that turn ORM metadata into dataset schemas.

## Why this project is used

Amazon QuickSight dashboards, analyses, datasets, themes and topics are nested JSON documents. This repository is a library for authoring them as code: typed builders over the CloudFormation AWS::QuickSight::* definition model, a calculated-field expression DSL with type inference, DataPrep v2 and v3 step chains with an offline simulator, a rule engine that checks definitions before deploy, and adapters that turn ORM metadata into dataset schemas.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Python, Java, Shell, Go, C#, HTML, JavaScript, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-quicksight, @aws-sdk/client-sts, @aws-sdk/credential-providers, @cfq/cli, @cfq/core, @cfq/widgets, @modelcontextprotocol/client, @modelcontextprotocol/server, @types/jest, @types/node, aws-cdk-lib, aws-sdk-client-mock, canonicalize, cdk-nag, commander, constructs, eslint, eslint-config-prettier, fast-check, jest, jest-junit, jsii, jsii-diff, jsii-docgen, jsii-pacmak, jsii-rosetta, prettier, projen, ts-jest, ts-node, tsx, typescript, typescript-eslint, yaml, zod
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: adapters/typescript/common/src/index.ts, adapters/typescript/drizzle/src/index.ts, adapters/typescript/prisma/src/index.ts, adapters/typescript/typeorm/src/index.ts

## Setup and usage

- Quick start: Install from a GitHub Release as Install describes, or build the packages from a
- Quick start: checkout as shown here.
- Quick start: > You need Node 22.13 or later (.nvmrc pins 22) and yarn 1 (classic), plus constructs ^10.5.0
- Quick start: > beside @cfq/core. To run a .ts entry, cfq synth also needs ts-node and typescript
- Quick start: > beside @cfq/cli. They are optional peer dependencies, so a plain install does not fetch them;
- Quick start: > a .js entry needs neither. cfq plan and cfq apply read AWS credentials from the SDK default
- Quick start: > chain. cfq synth and cfq validate never call AWS.
- Quick start: From the repository root, install and build:

## Limitations and caveats

- Limitations and non-goals: - Validation is offline and schema-level. A definition can pass every rule and still be refused by
- Limitations and non-goals: the service, and cfq apply then stops at the first failed step.
- Limitations and non-goals: - cfq plan compares nothing with the deployed state, so every existing resource gets an update
- Limitations and non-goals: - cfq apply never deletes a resource or revokes a permission. Remove those with the AWS CLI.
- Limitations and non-goals: - The generated model is as current as its schema snapshot. A QuickSight property added after the
- Limitations and non-goals: snapshot has no member until the model is regenerated.
- Limitations and non-goals: - On Windows the 0600 file mode does nothing, so keep the assembly directory private.
- Limitations and non-goals: The limitations page lists the rest and how each one shows up.

## Evidence and provenance

- README: https://github.com/awslabs/constructs-for-quicksight/blob/main/README.md
- README SHA: 7a5c287d8ba392910c095777c272b145db05311c
- Manifests: package.json, smoke/package.json, packages/cdk/package.json, packages/cli/package.json, packages/core/package.json, packages/mcp/package.json
- Sampled source files: adapters/typescript/common/src/index.ts, adapters/typescript/drizzle/src/index.ts, adapters/typescript/prisma/src/index.ts, adapters/typescript/typeorm/src/index.ts
- Git tree state: captured
- Evidence fingerprint: 7c4588c85effcd5598f46afb982cd5355393f581dc10480f809c82d096d50364

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
