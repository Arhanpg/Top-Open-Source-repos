# dotnet/extensions

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/extensions
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T23:55:18+00:00

## Project purpose

This repository contains a suite of libraries that provide facilities commonly needed when creating production-ready applications. Initially developed to support high-scale and high-availability services within Microsoft, such as Microsoft Teams, these libraries deliver functionality that can help make applications more efficient, more robust, and more manageable.

## Why this project is used

This repository contains a suite of libraries that provide facilities commonly needed when creating production-ready applications.

## Core features

- AI: Abstractions and middlewares for working with generative AI models and services.: AI: Abstractions and middlewares for working with generative AI models and services.
  - Evidence: README.md#Enriched Capabilities
- Compliance: Mechanisms to help manage application data according to privacy regulations and policies, which includes a data annotation framework, audit report g: Compliance: Mechanisms to help manage application data according to privacy regulations and policies, which includes a data annotation framework, audit report generation, and telemetry redaction.
  - Evidence: README.md#Enriched Capabilities
- Diagnostics: Provides a set of APIs that can be used to gather and report diagnostic information about the health of a service.: Diagnostics: Provides a set of APIs that can be used to gather and report diagnostic information about the health of a service.
  - Evidence: README.md#Enriched Capabilities
- Contextual Options: Extends the .NET Options model to enable experimentations in production.: Contextual Options: Extends the .NET Options model to enable experimentations in production.
  - Evidence: README.md#Enriched Capabilities
- Resilience: Builds on top of the popular Polly library to provide sophisticated resilience pipelines to make applications robust to transient errors.: Resilience: Builds on top of the popular Polly library to provide sophisticated resilience pipelines to make applications robust to transient errors.
  - Evidence: README.md#Enriched Capabilities
- Telemetry: Sophisticated telemetry facilities provide enhanced logging, metering, tracing, and latency measuring functionality.: Telemetry: Sophisticated telemetry facilities provide enhanced logging, metering, tracing, and latency measuring functionality.
  - Evidence: README.md#Enriched Capabilities
- AspNetCore extensions: Provides different middlewares and extensions that can be used to build high-performance and high-availability ASP.NET Core services.: AspNetCore extensions: Provides different middlewares and extensions that can be used to build high-performance and high-availability ASP.NET Core services.
  - Evidence: README.md#Enriched Capabilities
- Static Analysis: Curated static analysis settings to help improve your code.: Static Analysis: Curated static analysis settings to help improve your code.
  - Evidence: README.md#Enriched Capabilities
- Testing: Dramatically simplifies testing around common .NET abstractions such as ILogger and the TimeProvider.: Testing: Dramatically simplifies testing around common .NET abstractions such as ILogger and the TimeProvider.
  - Evidence: README.md#Enriched Capabilities

## Technology stack

- Languages: C#, TypeScript, PowerShell, Shell, HTML, JavaScript, CSS, Python, CMake, Batchfile, F#
- Frameworks/libraries: Unknown / not established
- Dependency names: @eslint/js, @fluentui/react-components, @fluentui/react-icons, @leeoniya/ufuzzy, @testing-library/jest-dom, @testing-library/react, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, azure-devops-extension-sdk, azure-pipelines-task-lib, babel-plugin-transform-amd-to-commonjs, commander, dompurify, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, glob, globals, jsdom, marked, pdfjs-dist, react, react-dom, react-markdown, remark-gfm, tailwindcss, tfx-cli, typescript, typescript-eslint, vite, vite-plugin-singlefile, vitest
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Libraries/Microsoft.Extensions.AI.Evaluation.Reporting/TypeScript/azure-devops-report/src/azure-devops-extension-api/Common/index.ts, src/Libraries/Microsoft.Extensions.AI.Evaluation.Reporting/TypeScript/azure-devops-report/src/azure-devops-extension-api/Core/index.ts, src/Libraries/Microsoft.Extensions.AI.Evaluation.Reporting/TypeScript/azure-devops-report/src/azure-devops-extension-api/index.ts, src/Libraries/Microsoft.Extensions.AI.Evaluation.Reporting/TypeScript/azure-devops-report/tasks/PublishAIEvaluationReport/index.js

## Setup and usage

No setup information established.

## Limitations and caveats

- Reporting security issues and security bugs: Security issues and bugs should be reported privately, via email, to the Microsoft Security Response Center (MSRC) . You should receive a response within 24 hours. If for some reason you do not, please follow up via email to ensure we received your original message. Further information, including the MSRC PGP key, can be found in the Security TechC
- Reporting security issues and security bugs: Also see info about related Microsoft .NET Core and ASP.NET Core Bug Bounty Program.

## Evidence and provenance

- README: https://github.com/dotnet/extensions/blob/main/README.md
- README SHA: f545f890fb116a1a961449ab3f60d1f0de565b54
- Manifests: src/ProjectTemplates/Microsoft.Extensions.AI.Templates/package.json, src/Libraries/Microsoft.Extensions.AI.Evaluation.Reporting/TypeScript/package.json, src/Libraries/Microsoft.Extensions.AI.Evaluation.Reporting/TypeScript/azure-devops-report/tasks/PublishAIEvaluationReport/package.json
- Sampled source files: src/Libraries/Microsoft.Extensions.AI.Evaluation.Reporting/TypeScript/azure-devops-report/src/azure-devops-extension-api/Common/index.ts, src/Libraries/Microsoft.Extensions.AI.Evaluation.Reporting/TypeScript/azure-devops-report/src/azure-devops-extension-api/Core/index.ts, src/Libraries/Microsoft.Extensions.AI.Evaluation.Reporting/TypeScript/azure-devops-report/src/azure-devops-extension-api/index.ts, src/Libraries/Microsoft.Extensions.AI.Evaluation.Reporting/TypeScript/azure-devops-report/tasks/PublishAIEvaluationReport/index.js
- Git tree state: captured
- Evidence fingerprint: c75a86b69687aad6cf09dd9581d4c5d1c6d86158d7c1941e5a470378ebb59dcc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
