# Azure/PSDocs.Azure

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/PSDocs.Azure
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T09:06:11+00:00

## Project purpose

Generate markdown from Azure infrastructure as code (IaC) artifacts.

## Why this project is used

Generate documentation from Azure infrastructure as code (IaC) artifacts.

## Core features

- Ready to go - Use pre-built templates.: Ready to go - Use pre-built templates.
  - Evidence: README.md#Features
- DevOps - Generate within a continuous integration (CI) pipeline.: DevOps - Generate within a continuous integration (CI) pipeline.
  - Evidence: README.md#Features
- Cross-platform - Run on MacOS, Linux, and Windows.: Cross-platform - Run on MacOS, Linux, and Windows.
  - Evidence: README.md#Features

## Technology stack

- Languages: C#, PowerShell, HTML, TypeScript, JavaScript, Bicep, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @eslint/js, @types/mocha, @types/node, @types/vscode, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vscode/test-electron, @vscode/vsce, esbuild, eslint, glob, mocha, typescript, typescript-eslint
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/psdocs-azure/src/PSDocs.Azure/Configuration/OutputEncoding.cs, packages/psdocs-azure/src/PSDocs.Azure/Configuration/OutputOption.cs, packages/psdocs-azure/src/PSDocs.Azure/Configuration/PSDocumentOption.cs, packages/psdocs-azure/src/PSDocs.Azure/Data/Metadata/ITemplateLink.cs

## Setup and usage

- Getting started: The follow example uses PSDocs for Azure to generate markdown from an Azure template.
- Getting started: The source template and generated output are provided below.
- Getting started: - [Azure template][source-template]
- Getting started: - [Output markdown][output-template]
- Getting started: For frequently asked questions, see the [FAQ].

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/PSDocs.Azure/blob/main/README.md
- README SHA: 969e423e750335958f9f3fd32d9c696ceae1530e
- Manifests: .devcontainer/Dockerfile, packages/vscode-extension/package.json
- Sampled source files: packages/psdocs-azure/src/PSDocs.Azure/Configuration/OutputEncoding.cs, packages/psdocs-azure/src/PSDocs.Azure/Configuration/OutputOption.cs, packages/psdocs-azure/src/PSDocs.Azure/Configuration/PSDocumentOption.cs, packages/psdocs-azure/src/PSDocs.Azure/Data/Metadata/ITemplateLink.cs
- Git tree state: captured
- Evidence fingerprint: 54d5e189a4b2d5a8f5ed56d2b00f332d806fdfa776f66bf85bc32ba8f675e25b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
