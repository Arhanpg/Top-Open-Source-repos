# awslabs/aws-cloudformation-stacks-graph

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-cloudformation-stacks-graph
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T19:05:04+00:00

## Project purpose

Generate a network diagram of the CloudFormation stacks using the import/export dependencies that exist amongst them.

## Why this project is used

Generate a network diagram of the CloudFormation stacks using the import/export dependencies that exist amongst them.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-cloudformation, @aws-sdk/credential-provider-node, @mermaid-js/mermaid-cli, @types/args, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, args, eslint, eslint-config-prettier, eslint-plugin-import, eslint-plugin-jasmine, eslint-plugin-no-only-tests, eslint-plugin-prettier, husky, import-sort-style-module, lint-staged, prettier, prettier-plugin-import-sort, sort-package-json, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/mermaid/index.ts, src/CloudFormationGraph.ts, src/mermaid/MermaidConfig.ts, src/mermaid/MermaidConfigSettings.ts

## Setup and usage

- Usage: 1. Install the application
- Usage: npm install --global aws-cloudformation-stacks-graph
- Usage: 2. Run the application against all stacks in a given AWS account and region
- Usage: cfn-stacks-graph --profile="profile" --region="your-region"

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-cloudformation-stacks-graph/blob/main/README.md
- README SHA: 97d9d08240c75690a67a42ba35712c761bdfddf3
- Manifests: package.json
- Sampled source files: src/mermaid/index.ts, src/CloudFormationGraph.ts, src/mermaid/MermaidConfig.ts, src/mermaid/MermaidConfigSettings.ts
- Git tree state: captured
- Evidence fingerprint: 72c1b88df6748f818b6623eeb32d59d2cb9611fcd9d9074530747bdbc854b869

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
