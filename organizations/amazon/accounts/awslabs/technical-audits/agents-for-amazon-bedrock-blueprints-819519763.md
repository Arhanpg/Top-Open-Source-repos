# awslabs/agents-for-amazon-bedrock-blueprints

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/agents-for-amazon-bedrock-blueprints
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:10:29+00:00

## Project purpose

The Agent Blueprints feature aims to address the challenge of simplifying the process of getting started with building agents for Amazon Bedrock Agents. These constructs are available as an NPM module agents-for-amazon-bedrock-blueprints

## Why this project is used

The Agent Blueprints feature aims to address the challenge of simplifying the process of getting started with building agents for Amazon Bedrock Agents. These constructs are available as an NPM module agents-for-amazon-bedrock-blueprints

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-lambda-powertools/logger, @aws-sdk/client-bedrock-agent, @aws-sdk/client-lambda, @aws-sdk/client-secrets-manager, @aws-sdk/credential-providers, @eslint/js, @opensearch-project/opensearch, @types/aws-lambda, @types/eslint__js, @types/jest, @types/node, @types/prettier, @types/uuid, aws-cdk, aws-cdk-lib, constructs, esbuild, eslint, eslint-plugin-no-relative-import-paths, jest, prettier, source-map-support, ts-jest, ts-node, ts-retry, typescript, typescript-eslint, uuid
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/index.ts, lib/constructs/AgentActionGroup.ts, lib/constructs/AgentDefinitionBuilder.ts, lib/constructs/AgentKnowledgeBase.ts

## Setup and usage

- Getting Started: The easiest way to get started with Agent Blueprints is to follow our Getting Started guide.
- Usage: Run the following command to install the agents-for-amazon-bedrock-blueprints dependency in your project.
- Usage: npm i @aws/agents-for-amazon-bedrock-blueprints
- Usage: Here's an example of how to use the BedrockAgentBlueprintsConstruct:
- Usage: export class DemoTemplateStack extends cdk.Stack {
- Usage: constructor(scope: Construct, id: string, props?: cdk.StackProps) {
- Usage: super(scope, id, props);
- Usage: // 1. Define the agent definition

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/agents-for-amazon-bedrock-blueprints/blob/main/README.md
- README SHA: c5be7395bc8c7d5c4b7d5072c9e7677103f1a9cb
- Manifests: package.json
- Sampled source files: lib/index.ts, lib/constructs/AgentActionGroup.ts, lib/constructs/AgentDefinitionBuilder.ts, lib/constructs/AgentKnowledgeBase.ts
- Git tree state: captured
- Evidence fingerprint: d9809312e19b851c7f25380f4df12580f3fa2d9033f6301b1678341949aa8ad6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
