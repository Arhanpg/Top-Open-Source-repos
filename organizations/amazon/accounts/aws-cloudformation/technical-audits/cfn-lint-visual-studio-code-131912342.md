# aws-cloudformation/cfn-lint-visual-studio-code

- Company: Amazon
- Account: aws-cloudformation
- Repository: https://github.com/aws-cloudformation/cfn-lint-visual-studio-code
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-20T07:11:33+00:00

## Project purpose

VS Code CloudFormation Linter uses cfn-lint to lint your CloudFormation templates.

## Why this project is used

CloudFormation Linter IDE integration, autocompletion, and documentation

## Core features

- Uses cfn-lint to parse the template and show problems with it.: Uses cfn-lint to parse the template and show problems with it.
  - Evidence: README.md#Features
- Uses pydot to preview the template as a graph of resources.: Uses pydot to preview the template as a graph of resources.
  - Evidence: README.md#Features

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/lodash, @types/mocha, @types/node, @types/node-fetch, @types/vscode, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vscode/test-electron, eslint, fast-json-patch, glob, lodash, mocha, node-fetch, node-yaml-parser, prettier, semver, typescript, vscode-languageclient, vscode-languageserver, vscode-languageserver-textdocument, vscode-languageserver-types, vscode-uri, yaml-language-server
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: server/src/server.ts, client/src/@types/node-yaml-parser.d.ts, client/src/extension.ts, server/src/cfnServerInit.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-cloudformation/cfn-lint-visual-studio-code/blob/main/README.md
- README SHA: f5b58efa33115f79d4ffa5d1b80db19994dd0fa3
- Manifests: package.json, client/package.json, server/package.json
- Sampled source files: server/src/server.ts, client/src/@types/node-yaml-parser.d.ts, client/src/extension.ts, server/src/cfnServerInit.ts
- Git tree state: captured
- Evidence fingerprint: b505fe187580e11cde4e6000892274fa2552872de97d440296a1a777121e34e5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
