# aws-cloudformation/cloudformation-vscode

- Company: Amazon
- Account: aws-cloudformation
- Repository: https://github.com/aws-cloudformation/cloudformation-vscode
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T00:36:59+00:00

## Project purpose

Language support for AWS CloudFormation templates in JSON and YAML, powered by the AWS CloudFormation Language Server.

## Why this project is used

AWS CloudFormation VSCode

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @base2/pretty-print-object, @eslint/js, @types/node, @types/semver, @types/vscode, @types/yauzl, @vitest/coverage-v8, @vitest/eslint-plugin, @vscode/vsce, axios, cross-env, eslint, eslint-config-prettier, eslint-import-resolver-typescript, eslint-plugin-import, eslint-plugin-prettier, eslint-plugin-promise, eslint-plugin-security, eslint-plugin-unicorn, husky, jscpd, prettier, semver, ts-essentials, ts-loader, tsx, typescript, typescript-eslint, vitest, vscode-languageclient, webpack, webpack-bundle-analyzer, webpack-cli, yauzl
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/auth/AwsCredentials.ts, src/commands/Commands.ts, src/extension.ts, src/inlineCompletion/InlineCompletionProvider.ts

## Setup and usage

- Getting started: 1. Install the extension (see Installation).
- Getting started: 2. Open a CloudFormation template. The language server starts automatically and diagnostics appear in the editor and
- Getting started: 3. Pick the AWS region whose resource schemas you want to validate against: click the AWS Region item in the status
- Getting started: bar or run AWS CloudFormation: Update Region. The default is us-east-1, and the choice is remembered across
- Installation: Install **AWS CloudFormation** from the Visual Studio Code Marketplace or Open VSX, or download the .vsix package
- Installation: from the releases page and install it with
- Installation: code --install-extension aws-iac-vscode.vsix or **Extensions: Install from VSIX...** in VS Code.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-cloudformation/cloudformation-vscode/blob/main/README.md
- README SHA: 20017bdf080b4a8dbdc86c0295e8088001ad87d9
- Manifests: package.json
- Sampled source files: src/auth/AwsCredentials.ts, src/commands/Commands.ts, src/extension.ts, src/inlineCompletion/InlineCompletionProvider.ts
- Git tree state: captured
- Evidence fingerprint: 63d65997b922edc5ab302c24750e3de196b8612e01a1e0d1c742caa0caf985c5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
