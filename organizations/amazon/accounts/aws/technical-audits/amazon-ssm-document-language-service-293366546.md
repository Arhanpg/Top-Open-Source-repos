# aws/amazon-ssm-document-language-service

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-ssm-document-language-service
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T02:18:25+00:00

## Project purpose

AWS Systems Manager Document Language Service is a wrapper around vscode-json-languageservice, and yaml-language-server. It extends its functionality with validation, completions and snippets specific to AWS Systems Manager (SSM) documents.

## Why this project is used

AWS Systems Manager Document Language Service is a wrapper around vscode-json-languageservice, and yaml-language-server. It extends its functionality with validation, completions and snippets specific to AWS Systems Manager (SSM) documents.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, circular-dependency-plugin, eslint, eslint-config-prettier, eslint-plugin-header, eslint-plugin-prettier, glob-parent, terser-webpack-plugin, ts-loader, typescript, vscode-json-languageservice, vscode-languageserver, webpack, webpack-cli, yaml, yaml-language-server
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/build-scripts/bundleJsonSchema.ts, src/schema/automation/actions/approve.ts, src/schema/automation/actions/assertAwsResourceProperty.ts, src/schema/automation/actions/branch.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/amazon-ssm-document-language-service/blob/master/README.md
- README SHA: ee4d877c8641335a6c0b82c46d0bd00ae984af4f
- Manifests: package.json
- Sampled source files: src/build-scripts/bundleJsonSchema.ts, src/schema/automation/actions/approve.ts, src/schema/automation/actions/assertAwsResourceProperty.ts, src/schema/automation/actions/branch.ts
- Git tree state: captured
- Evidence fingerprint: d8a7812faf51d75d3e788905eb414f3b9e8e03f4a098f0f2e7ca608aa31da689

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
