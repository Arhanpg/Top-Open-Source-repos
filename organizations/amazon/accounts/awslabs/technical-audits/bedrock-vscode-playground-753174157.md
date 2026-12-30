# awslabs/bedrock-vscode-playground

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/bedrock-vscode-playground
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:41:55+00:00

## Project purpose

This is a Visual Studio Code (VS Code) extension which allows developers to easily explore and experiment with large language models (LLMs) available in Amazon Bedrock.

## Why this project is used

Explore and experiment with large language models (LLMs) available in Amazon Bedrock

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-bedrock, @aws-sdk/client-bedrock-runtime, @aws-sdk/credential-providers, @aws-sdk/types, @smithy/util-stream, @types/chai, @types/mocha, @types/node, @types/sinon, @types/sinon-chai, @types/vscode, @types/vscode-webview, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vscode/test-cli, @vscode/test-electron, @vscode/webview-ui-toolkit, aws-sdk-client-mock, chai, eslint, glob, mocha, prettier, sinon, sinon-chai, ts-loader, typescript, webpack, webpack-cli
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/bedrock/generator/index.ts, src/bedrock/index.ts, src/commands/generate/index.ts, src/commands/playground/index.ts

## Setup and usage

- Getting Started: You can install this extension from the VS Code Extension Marketplace
- Getting Started: This extension uses your local AWS credentials to invoke the Amazon Bedrock service. By default, the extension will use the default AWS profile. If you want to change the profile, you can update the bedrockPlayground.profileName setting in your User/Workspace settings.
- Getting Started: The extension will also use the us-west-2 region by default. To change the region, you can update the bedrockPlayground.region setting.
- Getting Started: > ⚠️ By using this tool, you understand that it uses Amazon Bedrock's InvokeModel API, which will incur AWS charges. The charges you incur from using Amazon Bedrock will be your responsibility. Please review the latest Amazon Bedrock pricing here before using this tool.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/bedrock-vscode-playground/blob/main/README.md
- README SHA: fcb054d3065497cde057d1a83d910ffbff6d243f
- Manifests: package.json
- Sampled source files: src/bedrock/generator/index.ts, src/bedrock/index.ts, src/commands/generate/index.ts, src/commands/playground/index.ts
- Git tree state: captured
- Evidence fingerprint: b25522cf0d47e2ef412c940766ed4bd00985e08630a8befb0b02747742b763d1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
