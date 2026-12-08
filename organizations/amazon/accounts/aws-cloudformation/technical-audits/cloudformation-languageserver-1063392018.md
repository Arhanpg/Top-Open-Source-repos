# aws-cloudformation/cloudformation-languageserver

- Company: Amazon
- Account: aws-cloudformation
- Repository: https://github.com/aws-cloudformation/cloudformation-languageserver
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T07:49:03+00:00

## Project purpose

The AWS CloudFormation Language Server provides auto-completion, validation, navigation, and refactoring for CloudFormation templates. The server implements the Language Server Protocol (LSP) to enable code editors to offer intelligent editing support for JSON and YAML Infrastructure as Code templates.

## Why this project is used

AWS CloudFormation Language Server

## Core features

- **Multi-Format Support** - JSON and YAML CloudFormation template processing: **Multi-Format Support** - JSON and YAML CloudFormation template processing
  - Evidence: README.md#Advanced Capabilities
- **Partial Parsing** - Completion in incomplete or malformed templates: **Partial Parsing** - Completion in incomplete or malformed templates
  - Evidence: README.md#Advanced Capabilities
- **Regional Schemas** - Automatic schema retrieval and caching for different AWS regions: **Regional Schemas** - Automatic schema retrieval and caching for different AWS regions
  - Evidence: README.md#Advanced Capabilities
- **Tree-sitter Parsing** - Fast and accurate syntax parsing: **Tree-sitter Parsing** - Fast and accurate syntax parsing
  - Evidence: README.md#Advanced Capabilities

## Technology stack

- Languages: TypeScript, Go, JavaScript, Go Template, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-cloudcontrol, @aws-sdk/client-cloudformation, @aws-sdk/client-controlcatalog, @aws-sdk/client-iam, @aws-sdk/client-s3, @aws-sdk/client-sts, @aws-sdk/credential-provider-node, @aws-sdk/types, @aws/cloudformation-guard, @aws/cloudformation-validate, @base2/pretty-print-object, @eslint/js, @opentelemetry/api, @opentelemetry/exporter-metrics-otlp-http, @opentelemetry/instrumentation-runtime-node, @opentelemetry/resources, @opentelemetry/sdk-metrics, @smithy/util-waiter, @tree-sitter-grammars/tree-sitter-yaml, @types/archiver, @types/js-yaml, @types/luxon, @types/node, @types/proper-lockfile, @types/semver, @types/yargs, @types/yauzl, @vitest/coverage-v8, @vitest/eslint-plugin, archiver, async-mutex, aws-sdk-client-mock, axios, copy-webpack-plugin, cross-env, deep-object-diff, eslint, eslint-config-prettier, eslint-import-resolver-typescript, eslint-plugin-import, eslint-plugin-prettier, eslint-plugin-promise, eslint-plugin-security, eslint-plugin-unicorn, fast-deep-equal, fuse.js, github.com/davecgh/go-spew, github.com/inconshreveable/mousetrap, github.com/pmezard/go-difflib, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stretchr/testify, gopkg.in/yaml.v3, husky, ini, jose, js-yaml, jscpd, lmdb, lru-cache, luxon, minimatch, node-loader, partial-json, pino, pino-pretty, prettier, process, proper-lockfile, pyodide, semver, tree-sitter, tree-sitter-json, ts-essentials, ts-loader, ts-node, ts-sinon, tsx, typescript, typescript-eslint, vitest, vscode-languageserver, vscode-languageserver-textdocument, vscode-uri, webpack, webpack-bundle-analyzer, webpack-cli, webpack-node-externals, worker-loader, yaml, yargs, yauzl, zod
- Build/package tools: Go module manifest, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cfn-init/cmd/main.go, tst/resources/templates/artifact/code/app.py, cfn-init/cmd/create.go, cfn-init/cmd/create_test.go

## Setup and usage

- Installation: For standalone editors like Neovim, Emacs, Helix, or Sublime Text, install the @aws/cloudformation-languageserver package with npm install -g @aws/cloudformation-languageserver or download a platform build from GitHub Releases; see the Installation Guide.
- Installation: For JetBrains and Visual Studio Code, the language server is bundled with the ***AWS Toolkit*** extension.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-cloudformation/cloudformation-languageserver/blob/main/README.md
- README SHA: 1662055ad938e9b7674917788e7f72c9f5a88d7f
- Manifests: package.json, cfn-init/go.mod
- Sampled source files: cfn-init/cmd/main.go, tst/resources/templates/artifact/code/app.py, cfn-init/cmd/create.go, cfn-init/cmd/create_test.go
- Git tree state: captured
- Evidence fingerprint: 44b4e4aa26269c017b9324c72eef90f81425390a60516632bac7d3724fa44ab8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
