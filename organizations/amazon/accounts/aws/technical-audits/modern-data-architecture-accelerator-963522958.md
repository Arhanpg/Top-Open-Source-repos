# aws/modern-data-architecture-accelerator

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/modern-data-architecture-accelerator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:18:36+00:00

## Project purpose

_Formerly the Modern Data Architecture Accelerator (MDAA)_

## Why this project is used

_Formerly the Modern Data Architecture Accelerator (MDAA)_

## Core features

- **Built for AI workloads**: Deploy Amazon Bedrock AgentCore Runtime, Gateway, and Harness, Bedrock Knowledge Bases, and Bedrock Guardrails. Agents run inside yo: **Built for AI workloads**: Deploy Amazon Bedrock AgentCore Runtime, Gateway, and Harness, Bedrock Knowledge Bases, and Bedrock Guardrails. Agents run inside your VPC, every endpoint requires IAM or JWT authentication, and the Bedrock Settings module adds model invocation logging.
  - Evidence: README.md#Key Features
- **Deploy in minutes, not months**: Starter kits go from zero to a working environment in 15–45 minutes. No custom code required.: **Deploy in minutes, not months**: Starter kits go from zero to a working environment in 15–45 minutes. No custom code required.
  - Evidence: README.md#Key Features
- **Security and compliance built in**: All modules enforce encryption, least-privilege IAM, and audit logging. Validated against AWS Solutions, NIST 800-53, HIPA: **Security and compliance built in**: All modules enforce encryption, least-privilege IAM, and audit logging. Validated against AWS Solutions, NIST 800-53, HIPAA, and PCI-DSS rulesets.
  - Evidence: README.md#Key Features
- **Configuration-driven**: Define your environment in YAML files. Change what you need, leave the rest as secure defaults.: **Configuration-driven**: Define your environment in YAML files. Change what you need, leave the rest as secure defaults.
  - Evidence: README.md#Key Features
- **Extend as you grow**: Start with a kit, then add modules for analytics, AI, governance, or data pipelines as your needs evolve.: **Extend as you grow**: Start with a kit, then add modules for analytics, AI, governance, or data pipelines as your needs evolve.
  - Evidence: README.md#Key Features
- **Multi-account and multi-region**: Deploy across accounts and regions with built-in cross-account trust.: **Multi-account and multi-region**: Deploy across accounts and regions with built-in cross-account trust.
  - Evidence: README.md#Key Features

## Technology stack

- Languages: TypeScript, Python, Shell, JavaScript, Scala, Cedar, Jupyter Notebook, Dockerfile, PowerShell
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-mdaa/config, @aws-mdaa/devops, @aws-mdaa/init-assets, @aws-mdaa/schemas, @aws-mdaa/starter-kits, @aws-mdaa/testing, @nx/nx-darwin-arm64, @nx/nx-darwin-x64, @nx/nx-freebsd-x64, @nx/nx-linux-arm-gnueabihf, @nx/nx-linux-arm64-gnu, @nx/nx-linux-arm64-musl, @nx/nx-linux-x64-gnu, @nx/nx-linux-x64-musl, @nx/nx-win32-arm64-msvc, @nx/nx-win32-x64-msvc, @types/jest, @types/js-yaml, @types/node, @types/prettier, @types/prompts, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, ajv, asteval, aws-cdk, checkov, command-exists, command-line-args, core-js-pure, eslint, eslint-config-prettier, eslint-plugin-jest, eslint-plugin-prettier, husky, jest, js-yaml, jsii, jsii-config, jsii-pacmak, jsii-rosetta, lint-staged, lodash, nx, prettier, prompts, semver, ts-jest, ts-node, typedoc, typescript, typescript-json-schema, yaml
- Build/package tools: Docker build configuration, npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/apps/ai/bedrock-agentcore-policy-app/lib/index.ts, packages/apps/ai/bedrock-agentcore-runtime-app/lib/index.ts, packages/apps/ai/bedrock-builder-app/lib/index.ts, packages/apps/ai/bedrock-settings-app/lib/index.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See SECURITY.md for details on the security design principles and compliance approach.
- Security: See CONTRIBUTING.md for information on reporting security issues.

## Evidence and provenance

- README: https://github.com/aws/modern-data-architecture-accelerator/blob/main/README.md
- README SHA: b4e62c9df226ca1503e1b457417e1cd75b89199c
- Manifests: package.json, .pipeline/Dockerfile, schemas/package.json, starter_kits/package.json, packages/cli/package.json, packages/cli/requirements.txt
- Sampled source files: packages/apps/ai/bedrock-agentcore-policy-app/lib/index.ts, packages/apps/ai/bedrock-agentcore-runtime-app/lib/index.ts, packages/apps/ai/bedrock-builder-app/lib/index.ts, packages/apps/ai/bedrock-settings-app/lib/index.ts
- Git tree state: captured
- Evidence fingerprint: bf6918dee72cde207af76d17c58731edbbdce876afc8f3ff0d24fc7900846675

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
